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