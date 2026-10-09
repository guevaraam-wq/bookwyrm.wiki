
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