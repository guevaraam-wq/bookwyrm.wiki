## Architectural Concern

One architectural concern is that `ReadingStatus.post()` in `bookwyrm/views/reading.py` handles several different responsibilities in one view method. It accesses `Shelf`, `Edition`, and `ShelfBook` models directly, manages cache invalidation, updates readthrough data, optionally creates a reading-status post, and can also unshelve a book. For example:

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
```

This puts a large amount of application logic in the view layer. As the reading-status behavior changes, this method can become harder to test and maintain because changes involving shelves, readthroughs, caching, or status posts may all require changes to the same operation.