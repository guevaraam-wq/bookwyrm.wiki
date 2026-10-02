### Information Expert — Applied Well

The `Shelf` class in `bookwyrm/models/shelf.py` applies Information Expert well. The shelf contains the information needed to determine whether it can be deleted, so the `deletable` property keeps that decision with the object that has the required data.

```python
@property
def deletable(self):
    """can the shelf be safely deleted?"""
    return self.editable and not self.shelfbook_set.exists()
```

This responsibility belongs in `Shelf` because the object already knows whether it is editable and whether it contains any `ShelfBook` relationships.


### Creator — Applied Well

The `Importer` class in `bookwyrm/importers/importer.py` applies the Creator pattern when it creates `ImportItem` objects. `Importer.create_item()` already has the `ImportJob`, index, raw data, and normalized data needed to initialize an import item, making it a logical place to be responsible for its creation.

```python
normalized = self.normalize_row(data, job.mappings)
normalized["shelf"] = (
    shelf_override if shelf_override else self.get_shelf(normalized)
)

ImportItem(
    job=job,
    index=index,
    data=data,
    normalized_data=normalized
).save()
```

Keeping this responsibility in the importer makes sense because it is already processing each row of the imported file and has all of the information required to construct the `ImportItem`.


### High Cohesion — Violated

`ReadingStatus.post()` in `bookwyrm/views/reading.py` shows a violation of High Cohesion because the method coordinates several different kinds of work. It handles shelf changes, cache invalidation, reading-history updates, optional status creation, and unshelving behavior.

```python
models.ShelfBook.objects.create(
    book=book, shelf=desired_shelf, user=request.user
)

update_readthrough_on_shelve(
    request.user,
    book,
    desired_shelf.identifier,
    start_date=request.POST.get("start_date"),
    finish_date=request.POST.get("finish_date"),
    stopped_date=request.POST.get("stopped_date"),
)

if request.POST.get("post-status"):
    if request.POST.get("content"):
        return CreateStatus.as_view()(request, "comment")
    privacy = request.POST.get("privacy")
    handle_reading_status(request.user, desired_shelf, book, privacy)
```

Because one method coordinates several separate responsibilities, changes to reading behavior can require modifying a large method that also handles unrelated details. Moving some of this coordination into more focused components would improve cohesion and make the behavior easier to test independently.