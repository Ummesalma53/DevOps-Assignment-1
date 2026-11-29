### Part 3, Task 2
Commands:

git status
git add.
git commit -m "Initial commit: README, answers.md and .gitignore"

Output:
ummesalma@DESKTOP-4IR262J:~/devops-assignment-1$ git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .gitignore
        README.md
        answers.md

nothing added to commit but untracked files present (use "git add" to track)

ummesalma@DESKTOP-4IR262J:~/devops-assignment-1$ git add .
ummesalma@DESKTOP-4IR262J:~/devops-assignment-1$ git commit -m "Initial commit: README. answers.md and .gitignore"
[main (root-commit) 569848d] Initial commit: README. answers.md and .gitignore
 3 files changed, 4 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 README.md
 create mode 100644 answers.md

![Part 3 Task 2](screenshots/p3t2.png)

[Explaination:]
.gitignore - files you dont want Git to track, here are: .env, *.log and tmp

git status shows only answers.md, README.md and .gitignore which is a proof

The files not to be tracked because they might contain passwords, API Keys, Tokens etc

Commit did: saved 3 tracked files
