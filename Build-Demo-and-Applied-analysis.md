To build BookWyrm locally, I needed Git, Docker Desktop, Docker Compose, and a web browser. I am using a Mac with Apple Silicon (arm64). I installed Docker Desktop 29.7.2 and used the version of Docker Compose included with Docker Desktop.
These are the commands I used cd ~/bookwyrm

git status

docker --version
uname -m

docker --version
docker compose version
docker info

cp .env.example .env
cp .env.dev.example .env.dev

./bw-dev create_secrets

./bw-dev dev up --build

./bw-dev dev runweb python manage.py admin_code

The initial build time took days to figure out as my Mac didn't like docker and Anubis. It took several days to find a solution on how to get it running. The first problem I had was that Docker was not installed. Running docker --version returned zsh: command not found: docker. I checked my Mac's architecture using uname -m, which returned arm64, and installed Docker Desktop for Apple Silicon.
After installing Docker Desktop, the docker command still returned command not found. I found that Docker itself was installed because /Applications/Docker.app/Contents/Resources/bin/docker --version worked. The problem was that Docker's command-line tools were not in my shell's PATH. I added ~/.docker/bin to my PATH in .zshrc and reloaded it with source ~/.zshrc. After that, the normal docker command worked.
Another problem happened after BookWyrm successfully built. Safari displayed an Anubis message saying cookies were disabled. I searched the repository and found Anubis configuration in docker-compose.yml, nginx configuration files, and anubis/botPolicy.yaml. The policy file also contained comments about Safari compatibility. Instead of changing BookWyrm's security configuration, I opened the local site in Chrome, where it worked.
When I returned to the project later, localhost:1333 displayed ERR_CONNECTION_REFUSED. Running docker ps -a showed that the Docker API could not be reached because the Docker daemon was not running. I reopened Docker Desktop and started BookWyrm again with ./bw-dev dev up, which made the local site available again.

BookWyrm's development documentation was mostly accurate and the main build commands worked. However, there were some problems specific to my development environment that required extra troubleshooting. The documentation did not solve the Docker PATH issue I experienced, and Safari caused problems when accessing the site through Anubis. Once Docker was configured correctly and I used Chrome, I was able to build and run BookWyrm successfully.





Analysis for BookWyrm is about understanding what the system needs to do and what is important to its users. For example, during analysis I could look at how readers keep track of books they have read, are currently reading, or want to read. I could also identify important concepts such as readers, books, shelves, reviews, and authors and look at how they relate to each other.
Design is about deciding how those ideas will actually work in BookWyrm. For example, after finding that readers need a way to organize their books, I would decide how shelves should be represented in the system and how users would add books to them. I would also decide how different parts of BookWyrm should work together to make this feature possible. Basically, analysis focuses on what BookWyrm needs to do, while design focuses on how BookWyrm will do it.
src="https://github.com/user-attachments/assets/26c836e6-43ea-4981-a346-78a836dd1a24" />


Domain concept | Where it lives in the code | How close is the match?
-- | -- | --
Reader | bookwyrm/models/user.py, class User | Partial match. The User class represents a reader, but it also includes account and system responsibilities beyond the simple idea of a reader.
Book | bookwyrm/models/book.py, class Book | Close match. The code has a direct Book class that closely represents the domain concept of a book.
Reading Activity | bookwyrm/models/readthrough.py, classes ReadThrough and ProgressUpdate | Poorer match. Reading activity is split across multiple code structures instead of being represented by one clear class.

The biggest representational gap is Reading Activity. In the domain model, it is one simple concept that represents a reader’s activity with a book. In the code, that idea is split between ReadThrough and ProgressUpdate. This can make the system harder to understand because a developer has to look at multiple classes to understand one domain concept.

## Initial Domain Model

The domain model below shows some of the main concepts involved in BookWyrm and how they are related.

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

    Reader "1" -- "0..*" Shelf : owns
    Shelf "0..*" -- "0..*" Book : contains
    Reader "1" -- "0..*" Review : writes
    Review "0..*" -- "1" Book : is about
    Author "0..*" -- "0..*" Book : writes
    Reader "1" -- "0..*" ReadingActivity : has
    ReadingActivity "0..*" -- "1" Book : involves
```


BookWyrm’s current development most closely resembles the Construction phase. The project is already a complete and working system, so the main work now is adding new features, fixing bugs, and improving existing parts of the application. Recent releases show changes such as new status image uploads, feed improvements, query performance fixes, Docker changes, and Anubis updates. This shows that the main architecture already exists and developers are continuing to improve the system through smaller changes.

A single BookWyrm iteration can begin with a bug report or an idea for an improvement. A developer then works on the change, submits it through a pull request, and the change can later be included in a release. The issue tracker shows this process with bugs being reported and then connected to pull requests that fix them. Releases then group many of these smaller changes together, including features, bug fixes, performance updates, and infrastructure changes. This shows that BookWyrm develops through many small iterations instead of making the entire system at once.
