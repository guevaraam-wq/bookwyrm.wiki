
## 1. Existing GoF Patterns

### Template Method
**Location:** `bookwyrm/importers/importer.py`

BookWyrm uses the Template Method pattern when importing books. The main `Importer` class handles the overall process, while classes such as `GoodreadsImporter` and `LibrarythingImporter` customize how information is processed.

This helps BookWyrm support different importing services without rewriting the entire process.

### Observer
**Location:** `bookwyrm/models/notification.py`

BookWyrm uses Django signals to respond to events. For example, when someone likes a post, the `notify_on_fav` function receives the event and creates a notification.

This is an example of Observer because different parts of the application can react to events without the original model directly managing the notifications.

### Adapter
**Location:** `bookwyrm/connectors/`

BookWyrm gets book information from services such as OpenLibrary and Inventaire. These services organize their data differently.

The connector classes translate that information into a common format so BookWyrm can work with multiple services more easily.

## 2. New GoF Pattern: Factory Method

**Location:** `bookwyrm/importers/importer_factory.py`

Previously, BookWyrm used a long series of `if` and `elif` statements to choose which importer to create.

I implemented the Factory Method pattern by creating an abstract `ImporterCreator` class and separate creator classes for each supported service.

Now the import view uses `ServiceImporterCreator` to select the correct importer.

This makes the code easier to organize and allows new importers to be added without expanding the original conditional statement.

**Testing:** All 12 selected tests passed, including 7 subtests.

## 3. GRASP Pattern: Information Expert

**Location:** `bookwyrm/views/imports/import_data.py`

Before the refactoring, the import view calculated how many books a user was still allowed to import.

I changed the view to use the existing `Importer.get_import_limit()` method instead.

This follows Information Expert because the importer already contains the logic needed to calculate import limits.

## 4. Before and After Comparison

Before these changes, the import view had more responsibility than necessary. It selected importer classes using multiple conditions and calculated import limits directly.

After the changes, Factory Method handles importer creation, while the importer class handles import-limit calculations.

This makes the code easier to read, reduces duplicated logic, and separates responsibilities more clearly.

## 5. Conclusion

These patterns helped me understand how design decisions affect a real open-source project. I learned that design patterns can make code easier to maintain, especially when an application supports several different services.

## 6. UML Diagrams

I created four Mermaid UML diagrams to show how these patterns work in BookWyrm.

- [[Template Method Diagram](https://github.com/guevaraam-wq/bookwyrm/blob/main/docs/a8-template-method.md)](https://github.com/guevaraam-wq/bookwyrm/blob/main/docs/a8-template-method.md)
- [[Observer Diagram](https://github.com/guevaraam-wq/bookwyrm/blob/main/docs/a8-observer.md)](https://github.com/guevaraam-wq/bookwyrm/blob/main/docs/a8-observer.md)
- [[Adapter Diagram](https://github.com/guevaraam-wq/bookwyrm/blob/main/docs/a8-adapter.md)](https://github.com/guevaraam-wq/bookwyrm/blob/main/docs/a8-adapter.md)
- [[Factory Method Diagram](https://github.com/guevaraam-wq/bookwyrm/blob/main/docs/a8-factory-method.md)](https://github.com/guevaraam-wq/bookwyrm/blob/main/docs/a8-factory-method.md)

## 7. Implementation Commits

**Factory Method:** [[View commit](https://github.com/guevaraam-wq/bookwyrm/commit/5880833d3)](https://github.com/guevaraam-wq/bookwyrm/commit/5880833d3)

**GRASP Information Expert:** [[View commit](https://github.com/guevaraam-wq/bookwyrm/commit/0c6f586c7)](https://github.com/guevaraam-wq/bookwyrm/commit/0c6f586c7)

**UML Diagrams:** [[View commit](https://github.com/guevaraam-wq/bookwyrm/commit/fee2f5e5a)](https://github.com/guevaraam-wq/bookwyrm/commit/fee2f5e5a)

## 8. AI Usage

I used ChatGPT to help identify design patterns in BookWyrm, understand unfamiliar code, create UML diagrams, and troubleshoot implementation errors. I also used it to help develop tests and organize my documentation. I reviewed the changes and ran tests to check that the implementation worked.

## 9. Code Examples of Existing Design Patterns

### 1. Template Method

**File:** `bookwyrm/importers/importer.py`

```python
class GoodreadsImporter(Importer):
    ...
```

The `GoodreadsImporter` class inherits from the main `Importer` class. The parent class handles the general importing process, while GoodreadsImporter can customize how Goodreads information is processed.

This is useful because BookWyrm can support different importing services without rewriting the entire import process.

### 2. Observer

**File:** `bookwyrm/models/notification.py`

```python
@receiver(models.signals.post_save, sender=Favorite)
def notify_on_fav(sender, instance, *args, **kwargs):
    Notification.notify(
        instance.status.user,
        instance.user,
        related_status=instance.status,
        notification_type=NotificationType.FAVORITE,
    )
```

This code runs when someone likes a post. Django sends a signal, and the `notify_on_fav` function responds by creating a notification.

This follows the Observer pattern because the notification system can react to events without the Favorite model having to create notifications directly.

### 3. Adapter

**File:** `bookwyrm/connectors/inventaire.py`

```python
yield SearchResult(
    title=search_result.get("label"),
    key=self.get_remote_id(search_result.get("uri")),
    author=search_result.get("description"),
    confidence=confidence,
    connector=self,
)
```

This code takes information from Inventaire and converts it into BookWyrm's `SearchResult` format.

This follows the Adapter pattern because it allows BookWyrm to work with information from different websites, even when those websites organize their data differently.

### 4. Factory Method (My Implementation)

**File:** `bookwyrm/importers/importer_factory.py`

```python
class GoodreadsCreator(ImporterCreator):
    def create_importer(self):
        return GoodreadsImporter()
```

Instead of having the import view decide which importer to create using a long list of conditions, I added creator classes that handle that responsibility.

This makes it easier to add support for new importing services without making the import view more complicated.

### 5. GRASP Information Expert (My Refactoring)

**File:** `bookwyrm/views/imports/import_data.py`

```python
site_settings = models.SiteSettings.get()
importer = Importer()
_, allowed_imports = importer.get_import_limit(request.user)

data["import_size_limit"] = site_settings.import_size_limit
data["import_limit_reset"] = site_settings.import_limit_reset
data["allowed_imports"] = allowed_imports
```

Previously, the import view calculated how many books a user could still import.

I changed it so the view calls the existing `get_import_limit()` method in the `Importer` class.

This follows GRASP Information Expert because the importer already knows how to calculate import limits, so that responsibility belongs there.

## 10. What I Learned

Working on this assignment helped me understand how design patterns are used in an actual software project. I learned that patterns like Factory Method can make code easier to expand, while GRASP principles can help keep responsibilities in the right classes. I also got more practice reading unfamiliar code, making changes, and testing them to make sure everything still worked.