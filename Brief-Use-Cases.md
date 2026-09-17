1. Record Finishing a Book
A logged-in reader records that they have finished reading a book by entering their reading dates and submitting the finish-reading form. BookWyrm moves the book to the user's "read" shelf and updates their reading record with the dates provided. This behavior is implemented in bookwyrm/views/reading.py, bookwyrm/models/readthrough.py, and bookwyrm/templates/snippets/reading_modals/finish_reading_modal.html.


2. Publish a Book Review
A logged-in reader publishes a review of a book by entering their review, optionally adding a title and rating, selecting a privacy setting, and submitting it. BookWyrm validates the information, processes the review content, and saves the completed review. This behavior is implemented in bookwyrm/views/status.py, bookwyrm/forms/status.py, bookwyrm/models/status.py, and bookwyrm/templates/snippets/create_status/review.html.


3. Import Reading History
A logged-in reader imports their existing reading history by selecting an import source, uploading a CSV file, and choosing their import options. BookWyrm creates an import job, processes the uploaded information, matches the imported books, and adds available reading information to the user's account. The user can then view the status of the import. This behavior is implemented in bookwyrm/views/imports/import_data.py, bookwyrm/importers/importer.py, bookwyrm/models/import_job.py, and bookwyrm/views/imports/import_status.py.