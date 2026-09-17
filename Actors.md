Primary Actor – Logged-in User:
A logged-in BookWyrm user is a primary actor who can perform actions in the system, such as submitting a report about another user.
Supporting Actor – External SMTP Email Server:
The external SMTP email server is a supporting actor that provides BookWyrm with the service needed to send email notifications, including notifications about moderation reports.

Offstage Actor – Reported User:
The reported user is an offstage actor because they are affected by a moderation report and its outcome without directly participating in the process of submitting the report.

evidence: bookwyrm/views/report.py, bookwyrm/settings.py, bookwyrm/emailing.py, and bookwyrm/models/report.py.