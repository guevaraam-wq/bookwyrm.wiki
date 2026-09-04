# Project Outcome Analysis

**Project:** BookWyrm  
**AI Assistant:** OpenAI Codex CLI
  
<img width="468" height="303" alt="image" src="https://github.com/user-attachments/assets/22a51a56-f0c1-494e-9f48-bb42833c38bf" />
<img width="468" height="303" alt="image" src="https://github.com/user-attachments/assets/bbd54565-3477-4270-bc4b-d4ad1c417505" />

Part 3: Set Up an AI Assistant That Can Read Your Whole Project
This is not the same as pasting code into a chat window. You need a tool that runs in your project directory and can open any file in the repository on its own. Pick one:
•	Claude Code: a command line tool you run inside your project folder.
•	Gemini CLI: Google’s command line assistant, also run inside your project folder.
•	OpenAI Codex CLI: same idea, from OpenAI.
•	An IDE assistant with whole-project access, if your IDE offers one and it can genuinely see every file rather than just the tab you have open.
Install it, then open a session in the directory where you cloned your fork. Before going further, verify that it can actually see your code by asking it something it could not answer otherwise:
List the top-level directories in this repository and describe what each one contains.
If it cannot answer that from your actual files, it is not reading your project and nothing else in this assignment will work. Fix that before continuing.
•	Screenshot 3: your assistant answering that question with your project’s real directory names.
 
<img width="468" height="303" alt="image" src="https://github.com/user-attachments/assets/551caa22-ce4d-449e-bfd4-607ab4ea5717" />

Part 4: Analyze Your Project Against the Seventeen Course Outcomes
For each outcome below, write one short paragraph explaining how your project will let you demonstrate it. Work through them with your assistant, but the claims are yours to defend.
Every paragraph must name real things from your codebase: actual file paths, directory names, class names, or functions. A paragraph that would read the same for any project earns no credit.
Some outcomes will fit your project badly. Say so plainly and explain why. Identifying a weak spot now is a useful result and is graded as full credit; discovering it in Week 11 is a problem. If an assistant tells you all seventeen are perfectly supported, it is guessing.
•	1. Describe and evaluate how iteration with an agile approach works to create a resilient OO analysis and design process such as the Unified Process.
•	
BookWyrm will let me work on an existing project and make changes to it little by little throughout the semester. For example, bookwyrm/models/user.py contains classes like User and KeyPair that I can study and make changes to over time. Since the project is already on GitHub, I can also use commits and branches to keep track of each change instead of trying to change the whole project at once.

•	2. Work in teams to design software.
•	
BookWyrm is a good project for working in teams because it is already a large open-source project on GitHub. Different team members could work on different parts of the project, such as bookwyrm/, celerywyrm/, or nginx/. We can also use Git branches and pull requests to work separately and then combine our work. There’s also a guideline to follow for contributors. 

•	3. Analyze a software application problem with use cases.

BookWyrm has many user actions that I can turn into use cases. For example, the Shelf class in bookwyrm/views/shelf/shelf.py handles users viewing and editing their bookshelves. I could make use cases such as "View a Shelf," "Edit a Shelf," or "Add a Book to a Shelf" and connect them to what the code actually does.

•	4. Produce a conceptual domain model with UML class diagram, associations, roles, multiplicities.

The models inside bookwyrm/models/ give me many classes and relationships that I can use to create a UML class diagram. For example, the User class in bookwyrm/models/user.py is connected to things like shelves, statuses, and other users. I can use these relationships to show classes, associations, and multiplicities in a UML diagram.

•	5. Use System Sequence Diagrams to illustrate operations.

I can use BookWyrm's user actions to create System Sequence Diagrams. For example, Shelf.get() in bookwyrm/views/shelf/shelf.py handles what happens when someone asks to view a bookshelf. I can make a diagram showing the user making the request, BookWyrm processing it, and the system returning the shelf information.
•	6. Produce operation contracts.

BookWyrm has functions that I can use to create operation contracts. For example, the post() method in the Shelf class in bookwyrm/views/shelf/shelf.py handles changes made to a shelf. I could describe what needs to be true before this operation happens and what should be true after the shelf is successfully changed.

•	7. Describe and evaluate the most common logical architectures for software systems and the nature of message passing among architectural components.

BookWyrm has several different parts that work together, which makes it useful for learning about software architecture. The main Django application is in bookwyrm/, background tasks are handled through celerywyrm/, and nginx/ contains web server configuration. BookWyrm also communicates with other servers using ActivityPub, including code in bookwyrm/models/activitypub_mixin.py.

•	8. Explain the nature and use of software patterns and give at least one illustrative example complete with code.

BookWyrm uses software patterns that I can find and explain using real code. One example is the Mixin pattern in bookwyrm/models/activitypub_mixin.py. Classes such as ActivitypubMixin and ObjectMixin allow different parts of the project to reuse the same ActivityPub features instead of rewriting the same code many times.

•	9. Demonstrate the basics of software object design and the assignment of responsibilities and collaborations with reference to GRASP.

BookWyrm gives different classes and functions their own responsibilities. For example, User.create_shelves() in bookwyrm/models/user.py is responsible for creating a user's default shelves. The Shelf class in bookwyrm/views/shelf/shelf.py handles requests involving those shelves. I can use examples like these to look at GRASP ideas such as deciding which object should be responsible for a task.

•	10. Use UML activity diagrams to analyze and model processes.

BookWyrm has processes with multiple steps that I can show in activity diagrams. For example, Shelf.get() in bookwyrm/views/shelf/shelf.py checks which shelf a user wants to see, gets the books, sorts or filters them, and returns the page. I can turn these steps and decisions into a UML activity diagram.

•	11. Use UML state diagrams to analyze and model states.

This outcome does not fit BookWyrm perfectly, but there are still things that can be modeled with states. In bookwyrm/models/user.py, User.create_shelves() creates shelves such as "To Read," "Currently Reading," "Read," and "Stopped Reading." I could use these as states in a diagram showing how a user's reading status for a book can change.

•	12. Demonstrate basic design principles.

BookWyrm gives me real examples of basic software design principles. For example, bookwyrm/models/activitypub_mixin.py puts shared ActivityPub features into mixins so the same code does not have to be copied into many different classes. I can use examples like this to look at ideas such as code reuse and separating different responsibilities.

•	13. Explain and implement test-driven development.

BookWyrm already has many tests inside bookwyrm/tests/, which gives me a place to learn how the project tests its code. However, having tests does not automatically mean the developers used test-driven development. To demonstrate TDD myself, I could write a test for one of my changes first, watch it fail, write the code needed to make it pass, and then improve the code if needed.

•	14. Exhibit a basic working knowledge of GUI development using an IDE.

BookWyrm has a web interface that I can work with using VS Code. For example, Shelf.get() in bookwyrm/views/shelf/shelf.py uses the shelf/shelf.html template to display shelf information to the user. I can edit the project's templates and other front-end files in VS Code and see how those changes affect what the user sees.

•	15. Produce a Software Architecture Document.

BookWyrm has enough different parts for me to create a Software Architecture Document. I could explain how the main bookwyrm/ Django application, celerywyrm/, nginx/, and postgres-docker/ work together. I could also include diagrams showing how information moves between these different parts of the system.

•	16. Write and present orally analyses of topics in software analysis and design.

There are many parts of BookWyrm that I could analyze in a paper or presentation. For example, I could explain the User class in bookwyrm/models/user.py, the Shelf class in bookwyrm/views/shelf/shelf.py, or how ActivitypubMixin works in bookwyrm/models/activitypub_mixin.py. I can keep the diagrams and other work I create for these analyses in my /docs directory.

•	17. Incorporate misuse/abuse cases in the system design.

BookWyrm is a social platform, so there are several possible misuse or abuse cases that I can study. For example, User.raise_not_editable() in bookwyrm/models/user.py helps prevent someone from editing something they should not be able to edit. I could create misuse cases involving someone trying to access private information, edit another user's account, or misuse BookWyrm's communication with other servers.
