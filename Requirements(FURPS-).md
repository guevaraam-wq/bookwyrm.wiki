Functional Requirement:
The system should allow users to add books to their shelves in order to organize the books they are reading. When a user changes a book's reading-status shelf, the system should remove the previous reading-status entry before adding the new one. This behavior is implemented in bookwyrm/views/shelf/shelf_actions.py in the shelve(request) function.


Usability Requirement:
The system should provide accessible forms that clearly identify input fields and display helpful error messages when information is entered incorrectly. The login form connects the username and password labels to their inputs and associates password errors with the password field for accessibility. This is implemented in bookwyrm/templates/landing/login.html and bookwyrm/templates/snippets/form_errors.html.


Reliability Requirement:
The system should maintain consistent data when creating generated notes so that a failed operation does not leave partially saved information in the database. The create_generated_note() function uses a database transaction so that related changes can be rolled back together if an error occurs. This is implemented in bookwyrm/status.py.


Performance Requirement:
The system should avoid unnecessarily recalculating a book's average rating by storing previously calculated ratings in a cache. When a cached rating is available, BookWyrm can reuse it instead of performing the database calculation again. This behavior is implemented in bookwyrm/templatetags/rating_tags.py in get_rating() and supported by bookwyrm/utils/cache.py.


Supportability Requirement:
The system should provide automated testing and code-quality checks to help developers identify problems as the software changes. BookWyrm's GitHub workflow runs tests with pytest, checks formatting and linting with Ruff, checks types with mypy, and checks for missing database migrations. These checks are configured in .github/workflows/python.yml.