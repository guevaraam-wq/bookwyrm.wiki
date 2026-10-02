# Logical Architecture

## Architectural Style

BookWyrm uses a hybrid layered and Model-View-Controller (MVC) architecture. The project separates major responsibilities into directories such as `bookwyrm/views`, `bookwyrm/models`, `bookwyrm/forms`, and `bookwyrm/templates`. The view classes act similar to controllers because they receive requests and coordinate the work needed to respond. For example, `bookwyrm/views/reading.py` imports `forms` and `models` and uses model classes such as `Shelf`, `Edition`, `ShelfBook`, and `ReadThrough`. The views also return templates such as `reading_progress/finish.html` to the user. The dependency direction generally moves from templates and requests into views, and then from views into forms and models. The models do not import from `bookwyrm.views`, which also supports this layered dependency direction. Other packages such as `importers` and `connectors` provide more specialized functionality, so BookWyrm is not a perfect textbook MVC system but instead combines MVC organization with a broader layered architecture.

## Logical Architecture Diagram

```mermaid
flowchart TD

    UI["Presentation Layer<br/>bookwyrm/templates<br/>bookwyrm/static"]

    VIEWS["Controller / View Layer<br/>bookwyrm/views"]

    FORMS["Form / Input Layer<br/>bookwyrm/forms"]

    SERVICES["Application / Supporting Components<br/>bookwyrm/importers<br/>bookwyrm/connectors<br/>bookwyrm/utils"]

    MODELS["Domain / Data Layer<br/>bookwyrm/models"]

    DB[("Database")]

    EXTERNAL["External Book / Federation Services"]

    UI --> VIEWS

    VIEWS --> FORMS
    VIEWS --> SERVICES
    VIEWS --> MODELS

    FORMS --> MODELS
    SERVICES --> MODELS

    MODELS --> DB

    SERVICES --> EXTERNAL
```

The diagram shows the main logical organization of BookWyrm. Requests move through the presentation and view layers, while the views coordinate forms, supporting components, and models. The model layer manages the domain data that is stored in the database. Importers and connectors also communicate with external services when outside book or federation data is needed.

## Interaction Diagram 1: Finish Reading a Book

This interaction diagram expands the `finish` system event from the Finish Reading SSD. Instead of treating BookWyrm as one system object, it shows the classes inside the application that collaborate to finish the operation.

```mermaid
sequenceDiagram
    actor Reader
    participant RS as ReadingStatus
    participant Shelf as Shelf
    participant Edition as Edition
    participant SB as ShelfBook
    participant RT as ReadThrough

    Reader->>RS: post(request, "finish", book_id)

    RS->>Shelf: get(identifier=READ_FINISHED, user)
    Shelf-->>RS: desired_shelf

    RS->>Edition: get(id=book_id)
    Edition-->>RS: book

    alt Book is on a different reading-status shelf
        RS->>SB: delete()
        SB-->>RS: deleted
    else Book is already on finished shelf
        RS-->>Reader: redirect
    end

    RS->>SB: create(book, desired_shelf, user)
    SB-->>RS: ShelfBook

    RS->>RS: update_readthrough_on_shelve(...)

    loop Existing active readthroughs
        RS->>RT: save(is_active=False)
        RT-->>RS: saved
    end

    RS->>RT: set finish_date
    RS->>RT: save()
    RT->>RT: set is_active=False
    RT-->>RS: saved

    opt User selected "post status"
        RS->>RS: handle_reading_status(...)
    end

    RS-->>Reader: redirect
```

## Interaction Diagram 2: Import Reading History

This interaction diagram shows how BookWyrm handles a reading history CSV import. The `Import` view validates the request, selects an importer, creates the import job, and starts the background import process.

```mermaid
sequenceDiagram
    actor Reader
    participant IV as Import
    participant IF as ImportForm
    participant GI as GoodreadsImporter
    participant IJ as ImportJob

    Reader->>IV: post(request)

    IV->>IF: ImportForm(request.POST, request.FILES)
    IF-->>IV: form

    IV->>IF: is_valid()
    IF-->>IV: valid / invalid

    alt Form is invalid
        IV-->>Reader: HttpResponseBadRequest
    else Form is valid
        IV->>GI: GoodreadsImporter()
        GI-->>IV: importer

        IV->>GI: create_job(user, csv_file, options)

        GI->>IJ: objects.create(...)
        IJ-->>GI: job

        loop Each CSV entry
            GI->>GI: create_item(job, index, entry, shelf_override)
        end

        GI-->>IV: job

        IV->>IJ: start_job()
        IJ->>IJ: save(task_id)
        IJ-->>IV: job started

        IV-->>Reader: redirect("/import/{job.id}")
    end
```

## Architectural Concern

One architectural concern is that `ReadingStatus.post()` in `bookwyrm/views/reading.py` handles several different responsibilities in one view method. It accesses `Shelf`, `Edition`, and `ShelfBook` models directly, manages cache invalidation, updates readthrough data, optionally creates a reading-status post, and can also unshelve a book.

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

## GRASP Findings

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