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