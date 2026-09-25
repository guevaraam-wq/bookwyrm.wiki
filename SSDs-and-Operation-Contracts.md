# Part 1: Domain Model

## Noun Phrase Analysis

| Noun Phrase | Found In | Decision | Why |
|---|---|---|---|
| Reader | Record Finishing a Book | Conceptual class | Person using the system |
| Book | Record Finishing a Book | Conceptual class | Book being read |
| Reading Activity | Record Finishing a Book | Conceptual class | Records reading progress |
| Shelf | Record Finishing a Book | Conceptual class | Organizes books |
| start date | Record Finishing a Book | Attribute | Date reading started |
| finish date | Record Finishing a Book | Attribute | Date reading finished |
| finish-reading form | Record Finishing a Book | Neither | User interface |
| Reader | Write and Post a Review | Conceptual class | Person writing the review |
| Book | Write and Post a Review | Conceptual class | Book being reviewed |
| Review | Write and Post a Review | Conceptual class | Represents the reader's review |
| rating | Write and Post a Review | Attribute | Rating given to the book |
| review text | Write and Post a Review | Attribute | Written content of the review |
| review form | Write and Post a Review | Neither | User interface |
| Reader | Import Reading History | Conceptual class | Person importing their history |
| Reading Import | Import Reading History | Conceptual class | Represents the reading history import |
| Book | Import Reading History | Conceptual class | Book contained in the import |
| Notification | Import Reading History | Conceptual class | Tells the reader the import is complete |
| import file | Import Reading History | Neither | File used to provide data |
| status | Import Reading History | Attribute | Describes the state of the import |

## Updated Domain Model

```mermaid
classDiagram

    class Reader {
        username
        displayName
    }

    class Book {
        title
        publicationDate
    }

    class Author {
        name
    }

    class Shelf {
        name
    }

    class Review {
        rating
        reviewText
    }

    class ReadingActivity {
        status
        startDate
        finishDate
    }

    class ReadingImport {
        status
    }

    class Notification {
        message
    }

    Reader "1" -- "0..*" Shelf : owns
    Shelf "0..*" -- "0..*" Book : contains
    Reader "1" -- "0..*" Review : writes
    Review "0..*" -- "1" Book : is about
    Author "0..*" -- "0..*" Book : writes
    Reader "1" -- "0..*" ReadingActivity : has
    ReadingActivity "0..*" -- "1" Book : involves
    Reader "1" -- "0..*" ReadingImport : starts
    ReadingImport "0..*" -- "0..*" Book : includes
    Reader "1" -- "0..*" Notification : receives
```

### Changes From Previous Model

My domain model was updated based on the three use cases. I added a finish date to ReadingActivity because the system needs to record when a reader finishes a book. I also added ReadingImport and Notification because importing reading history creates an import record and notifies the reader when the import is complete. The other main classes from my previous domain model stayed the same.

# Part 2: System Sequence Diagrams

## SSD 1: Record Finishing a Book

```mermaid
sequenceDiagram
    actor Reader
    participant S as BookWyrm

    Reader->>S: finishReading(bookId, startDate, finishDate)
    S-->>Reader: reading activity updated
```

## SSD 2: Write and Post a Review

```mermaid
sequenceDiagram
    actor Reader
    participant S as BookWyrm

    Reader->>S: postReview(bookId, rating, reviewText)
    S-->>Reader: review posted
```

## SSD 3: Import Reading History

```mermaid
sequenceDiagram
    actor Reader
    participant S as BookWyrm

    Reader->>S: importReadingHistory(importFile)
    S-->>Reader: import accepted
```

# Part 3: Operation Contracts

## Contract 1: Finish Reading

**Operation:** finishReading(bookId, startDate, finishDate)

**Cross-references:** Record Finishing a Book

**Preconditions:**
- The Reader is logged in.
- The Book exists.
- A ReadingActivity exists for the Reader and Book.

**Postconditions:**
- ReadingActivity.startDate was set to startDate.
- ReadingActivity.finishDate was set to finishDate.
- ReadingActivity.status was set to finished.
- The Book was associated with the Reader's read Shelf.

## Contract 2: Post Review

**Operation:** postReview(bookId, rating, reviewText)

**Cross-references:** Write and Post a Review

**Preconditions:**
- The Reader is logged in.
- The Book exists.

**Postconditions:**
- A Review instance was created.
- Review.rating was set to rating.
- Review.reviewText was set to reviewText.
- The Review was associated with the Reader.
- The Review was associated with the Book.

## Contract 3: Import Reading History

**Operation:** importReadingHistory(importFile)

**Cross-references:** Import Reading History

**Preconditions:**
- The Reader is logged in.
- The import file is available.

**Postconditions:**
- A ReadingImport instance was created.
- ReadingImport.status was set to started.
- The ReadingImport was associated with the Reader.

