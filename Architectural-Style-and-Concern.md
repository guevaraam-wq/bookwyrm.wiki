## Architectural Style

BookWyrm uses a hybrid layered and Model-View-Controller (MVC) architecture. The project separates major responsibilities into directories such as `bookwyrm/views`, `bookwyrm/models`, `bookwyrm/forms`, and `bookwyrm/templates`. The view classes act similar to controllers because they receive requests and coordinate the work needed to respond. For example, `bookwyrm/views/reading.py` imports `forms` and `models` and uses model classes such as `Shelf`, `Edition`, `ShelfBook`, and `ReadThrough`. The views also return templates such as `reading_progress/finish.html` to the user. The dependency direction generally moves from templates and requests into views, and then from views into forms and models. The models do not import from `bookwyrm.views`, which also supports this layered dependency direction. Other packages such as `importers` and `connectors` provide more specialized application and external-data functionality, so BookWyrm is not a perfect textbook MVC system but instead combines MVC organization with a broader layered architecture.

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