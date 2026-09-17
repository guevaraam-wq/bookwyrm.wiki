Use Case: Record Finishing a Book

Primary Actor:
Logged-in reader

Stakeholders and Interests:
The reader wants to accurately record that they finished a book, save their reading dates, and update their reading status.

Preconditions:
The reader is logged in, the book is on their “currently reading” shelf, and the reader has an active reading record for the book.

Success Guarantee:
The book is moved to the reader’s “read” shelf, the reading dates are saved, the reading record is marked inactive, and a finished-reading update is created.

Main Success Scenario:
The reader selects “Finish reading” for the book.
BookWyrm displays the finish-reading form with reading dates, a comment field, privacy options, and the option to post the update to the feed.
The reader enters their reading dates, selects their privacy setting, keeps “Post to feed” selected, and submits the form.
BookWyrm removes the previous reading-status shelf entry and adds the book to the reader’s “read” shelf.
BookWyrm saves the submitted dates and marks the reading record inactive.
BookWyrm creates a “finished reading” update for the book using the selected privacy setting.

Extensions:
3a. Reader enters a comment:
BookWyrm processes the comment as a status instead of generating the standard finished-reading update.
4a. Book is already on the “read” shelf:
BookWyrm redirects the reader to the referring page without updating the reading dates or creating another post.
5a. No active reading record exists:
BookWyrm creates a new reading record, applies the submitted dates, and continues processing the finished-reading update.

Special Requirements:
The reader must be authenticated to perform the reading-status action.
Implemented in:
bookwyrm/views/reading.py, bookwyrm/models/readthrough.py, bookwyrm/templates/snippets/reading_modals/finish_reading_modal.html, and bookwyrm/views/helpers.py.

Use Case: Publish a Book Review

Primary Actor:
Logged-in reader

Stakeholders and Interests:
The reader wants to share their thoughts about a book and optionally provide a numerical rating while controlling the privacy of their review.

Preconditions:
The reader is logged in and is viewing a book’s page.

Success Guarantee:
The reader’s review is validated, processed, and saved by BookWyrm.

Main Success Scenario:
The reader opens “Add your thoughts” in the book’s Reviews section.
BookWyrm displays the review form with fields for a title, rating, review text, privacy, and posting controls.
The reader enters a title and review, selects a rating and privacy setting, and selects “Post.”
BookWyrm validates the submitted review.
BookWyrm processes the review content, formats it, and saves the completed review.

Extensions:
3a. Reader includes a spoiler/content warning:
BookWyrm marks the review as sensitive and saves the content warning with the review.
3b. Reader leaves the rating blank:
BookWyrm accepts the written review without a numerical rating and continues processing it.
4a. Review fails validation:
BookWyrm does not save the review and redirects a normal browser request to the referring page.

Special Requirements:
A numerical rating, when provided, must be between 0.5 and 5.

Implemented in:
bookwyrm/views/status.py, bookwyrm/forms/status.py, bookwyrm/models/status.py, and bookwyrm/templates/snippets/create_status/review.html.

Use Case: Import Reading History

Primary Actor:
Logged-in reader

Stakeholders and Interests:
The reader wants to transfer existing reading information from another service into BookWyrm without manually recreating their reading history.

Preconditions:
The reader is logged in, imports are enabled, the reader has sufficient import allowance, and the reader has a valid CSV file from a supported source.

Success Guarantee:
BookWyrm creates and processes the import job and adds the available reading information from successfully matched entries to the reader’s account.

Main Success Scenario:
The reader opens the Import page.
BookWyrm displays the import source, file upload, review and shelf options, privacy setting, and Import button.
The reader selects Goodreads, uploads their CSV, chooses the desired import options and privacy setting, and selects “Import.”
BookWyrm validates the upload, reads the CSV, and creates an import job containing the imported entries.
BookWyrm queues the import and directs the reader to the import status page.
BookWyrm processes the entries, matches the books, saves the applicable shelf entries, reading records, and reviews, and completes the import job.
The reader reloads the import status page to view the completed results.
BookWyrm displays the imported entries and their import statuses.

Extensions:
4a. CSV file is empty or invalid:
BookWyrm stops the import and redisplays the page with a “Not a valid CSV file” message.
6a. A book cannot be matched:
BookWyrm records that it could not find a matching book and updates the import job with the failure.
6b. Reader already has the book on a shelf:
BookWyrm skips creating the imported shelf entry and continues processing the remaining reading records and reviews.

Special Requirements:
Imports must be enabled, and the uploaded CSV must use a supported import format.

Implemented in:
bookwyrm/views/imports/import_data.py, bookwyrm/importers/importer.py, bookwyrm/importers/goodreads_import.py, bookwyrm/models/import_job.py, and bookwyrm/views/imports/import_status.py.