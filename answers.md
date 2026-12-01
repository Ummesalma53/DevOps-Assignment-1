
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

## Part 2, Task 1:

Commands:
mkdir -p ~/assignment/linux/data/reports ~assignment/linux/data/archive
ls -R ~/assignment/linux
cd ~/assignment/linux
touch repprt.txt run.sh
chmod 640 report.txt
chmod 754 run.sh
ls -l

Output:
/home/ummesalma/assignment/linux/data/archive:

/home/ummesalma/assignment/linux/data/reports:
ummesalma@DESKTOP-4IR262J:~/devops-assignment-1$ ls -l ~/assignment/linux
total 4
drwxr-xr-x 4 ummesalma ummesalma 4096 Dec  1 12:41 data
-rw-r----- 1 ummesalma ummesalma    0 Dec  1 13:26 report.txt
-rwxr-xr-- 1 ummesalma ummesalma    0 Dec  1 13:26 run.sh

Explaination:
mkdir: creates folder and any missing parent folders in one go without any error
ls -R: it lists folders and all the content inside it level by level
report.txt, 640: owner can read & write, group can only read and others have no access

run.sh,754: owner can read, write and execute, group can read and execute and others can only read


Commands: 
grep error server.log: picks the matching lines
wc -l : counts the lines
And : 5 ERROR lines and 2 WARN lines

grep ERROR...| grep disk
Chains two filters so only lines containing both words are shown
 


Output:
ummesalma@DESKTOP-4IR262J:~/devops-assignment-1$ cd ~/assignment/linux
ummesalma@DESKTOP-4IR262J:~/assignment/linux$ printf 'INFO start\nERROR disk full\nINFO user login\nWARN slow response\nERROR timeout\nINFO user logout\nERROR disk full\nINFO backup done\nWARN memory high\nERROR timeout\nINFO restart\nERROR disk full\n' > server.log
ummesalma@DESKTOP-4IR262J:~/assignment/linux$ grep ERROR server.log | wc -l
5
ummesalma@DESKTOP-4IR262J:~/assignment/linux$ grep WARN server.log | wc -l
2
ummesalma@DESKTOP-4IR262J:~/assignment/linux$ grep ERROR server.log | grep disk
ERROR disk full
ERROR disk full
ERROR disk full


Commands: 
kill: sends SIGTERM(15), a polite request that lets the process clean up and exit.


