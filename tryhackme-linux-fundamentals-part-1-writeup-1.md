# TryHackMe: Linux Fundamentals Part 1 — My Write-Up

**Author:** Ismael Kumel
**Room:** Linux Fundamentals Part 1
**Difficulty:** Easy / Beginner
**Platform:** TryHackMe

---

## Why I Did This Room

Almost every security tool and server I'll ever touch runs on Linux, so I wanted to stop being nervous around the terminal. This room is the gentlest way in: no fancy exploits, just learning how to talk to the machine. Here's how it went, what I learned, and the mistakes I made along the way.

---

## Task 1 — Introduction

Nothing to solve here. The room explains that you'll learn to run basic commands, move around the filesystem, and use a few shell operators, all on a virtual machine you deploy in the browser.

---

### A Bit of Background on Linux

This task is mostly reading, and it was surprisingly interesting.

- Linux is not one single operating system. It's a family of **distributions** (Ubuntu, Debian, Fedora, Kali and so on) built around the same kernel.
- It's open source, which is a big reason it's everywhere: web servers, phones (Android), routers, smart TVs, even cars.
- Ubuntu is the distro used in this room, and it's a common choice for beginners.

**Takeaway:** Different distros look a bit different, but the core commands you learn here work on almost all of them.

---

### Interacting with Your First Linux Machine

I clicked **Start Machine** and waited about a minute for it to boot. After that I could use the split-screen view in the browser, which gives you a terminal right on the page. No SSH setup needed for this room.

**Tip:** If the terminal looks blank, give it another 30 seconds or hit refresh. Mine just needed patience.

---

## Task 2 — Talking to Linux

### `echo`
Prints whatever text you give it back to the screen.

```bash
echo TryHackMe
```

Output: `TryHackMe`

### `whoami`
Tells you which user you're currently logged in as.

```bash
whoami
```

**Answers**

| Question | Answer |
|---|---|
| Command to output the text "TryHackMe" | `echo TryHackMe` |
| Username you're logged in as on the machine | `tryhackme` |

---

## Task 3 — Finding Your Way Around

This is where it started to feel like I was actually *doing* something.

### `ls` — list what's in a folder
```bash
ls
```

### `cd` — change directory
```bash
cd Documents
```
Use `cd ..` to go back up one level.

### `cat` — print the contents of a file
```bash
cat note.txt
```

### `pwd` — print the working directory
Shows exactly where you are right now. I used this constantly when I got lost.

```bash
pwd
```

**Quick reference**

| Command | What it does |
|---|---|
| `ls` | Lists files and folders |
| `cd` | Moves into another directory |
| `cat` | Displays a file's contents |
| `pwd` | Shows your current location |

**Answers**

| Question | Answer |
|---|---|
| Command to list files in a directory | `ls` |
| Command to change directory | `cd` |
| Command to output the contents of a file | `cat` |
| Command to show the current directory | `pwd` |

> Check the room for the exact wording of each question. I'm summarising here, so match the answer to what's asked.

---

## Task 4 — Let the Machine Do the Searching

Scrolling through hundreds of lines by hand is a waste of time. Linux can do the hard work for you.

| Command | What it does | Example |
|---|---|---|
| `find` | Searches for files by their **name** | `find -name passwords.txt` |
| `grep` | Searches **inside** a file for text | `grep "password123" passwords.txt` |

You can use a **wildcard** (`*`) when you only remember part of a name:

```bash
find -name *.txt
```

### The challenge

There's a web server log file called `access.log` in the home folder. It's hundreds of lines long and somewhere inside is a flag.

**Step 1:** Return to the home folder.

```bash
cd /home/tryhackme
```

**Step 2:** Use `grep` to search the log for "THM".

```bash
grep "THM" access.log
```

**Step 3:** Copy the `THM{}` text that comes back.

**Answer**

| Question | Answer |
|---|---|
| After using `grep THM access.log`, a flag was found. What is the flag? | `THM{ACCESS}` |

---

## Task 5 — Shell Operators (Combining Commands)

Linux has special characters called **operators** that tell the shell how to handle commands. They let you chain commands together or *redirect* output somewhere else, like into a file.

| Operator | What it does |
|---|---|
| `&` | Runs the command in the **background**, so you don't have to wait for it to finish before doing something else. Handy for slow commands. |
| `&&` | Runs both commands, but waits for the first to finish before starting the next. Like a set of dominoes. |
| `>` | **Redirects** output into a file and **overwrites** anything already in it. |
| `>>` | Redirects output into a file but **appends** to the bottom instead of overwriting. |

**Example from the room**

```bash
echo hey > welcome
cat welcome
```

This creates a file called `welcome` containing "hey", and `cat` proves it worked.

### The hands-on part

**Step 1:** In one line, use `echo` to output "TryHackMe" and use `>` to store it in a file called `thm`.

```bash
echo "TryHackMe" > thm
cat thm
```

**Step 2:** Now do it again, but use `>>` with the text "thm", then check the file with `cat`.

```bash
echo "thm" >> thm
cat thm
```

You'll see the file now has **both** lines. The first one wasn't wiped out, which is exactly the difference between `>` and `>>`.

**My mistake:** At first I used `>` when I meant `>>` and wiped out the file contents. It's one character, but it matters a lot. Always double-check before you hit Enter.

---

## What I Learned

1. The terminal is less scary than it looks. A handful of commands cover most of what you need day to day.
2. `pwd` and `ls` are my safety net when I feel lost.
3. `grep` and `find` will save a huge amount of time later, especially with logs.
4. `>` overwrites and `>>` appends. Remember it.

## Commands Cheat Sheet

```bash
echo <text>          # print text
whoami               # current user
ls                   # list files
cd <dir>             # change directory
pwd                  # current location
cat <file>           # show file contents
find -name <file>    # find a file by name
grep "<text>" <file> # search inside a file
cmd &                # run in background
cmd1 && cmd2         # run cmd2 if cmd1 succeeds
cmd > file           # overwrite file with output
cmd >> file          # append output to file
```

## Final Thoughts

This was a great first step. I went in unsure and came out comfortable moving around a Linux machine. Next up: **Linux Fundamentals Part 2**.

*Thanks for reading!*

---

## Proof of Completion

All 5 tasks done, room completed at 100%.

![TryHackMe Linux Fundamentals Part 1 - all 5 room tasks completed](room-tasks.jpg)
