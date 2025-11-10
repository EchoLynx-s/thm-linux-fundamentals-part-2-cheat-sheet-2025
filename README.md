# TryHackMe: Linux Fundamentals Part 2 — 2025 Cheat Sheet (EchoLynx)

_A fast, practical companion to the **Linux Fundamentals Part 2** room. Exact Q&A, step-by-step notes, and a script-ready walkthrough — updated **Nov 10, 2025**._

> **Ethical note:** This content is for lawful training environments (e.g., TryHackMe). Do not attempt unauthorized access to systems. You’re responsible for how you use this material.

---

## Table of Contents
- [TL;DR — What you’ll do](#tldr--what-youll-do)
- [Room Q&A (exact answers)](#room-qa-exact-answers)
- [Step-by-step Walkthrough (script-ready)](#step-by-step-walkthrough-script-ready)
- [Commands Quick Reference](#commands-quick-reference)
- [Mini-Glossary (2025)](#mini-glossary-2025)
- [2025 Notes & Tips](#2025-notes--tips)
- [Next Steps](#next-steps)
- [Attribution](#attribution)

---

## TL;DR — What you’ll do
- **Task 1:** Quick intro + what this room covers.  
- **Task 2:** Deploy target + AttackBox and log in via **SSH**.  
- **Task 3:** Learn flags/switches, `--help`, and **man** pages (pager controls).  
- **Task 4:** Create / copy / move / delete files and identify file types.  
- **Task 5:** Read permissions and switch users with `su`.  
- **Task 6:** Know your roots: `/etc`, `/var`, `/root`, `/tmp`.  
- **Task 7–8:** Recap, terminate the box, and jump to Part 3.

---

## Room Q&A (exact answers)

### Task 1 — Introduction
- Let’s proceed! → **No answer needed**

### Task 2 — Accessing Your Linux Machine Using SSH
- I’ve logged into the Linux Fundamentals Part 2 machine using SSH! → **No answer needed**

### Task 3 — Introduction to Flags and Switches
- What directional arrow key would we use to navigate down the manual page? → **down**  
- What flag would we use to display the output in a “human-readable” way? → **-h**

### Task 4 — Filesystem Interaction Continued
- How would you create the file named `newnote`? → `touch newnote`  
- On the deployable machine, what is the file type of `unknown1` in `tryhackme`’s home directory? → **ASCII text**  
- How would we move the file `myfile` to the directory `myfolder`? → `mv myfile myfolder`  
- What are the contents of this file? → **THM{FILESYSTEM}**  
- Continue to apply your knowledge… → **No answer needed**

### Task 5 — Permissions 101
- On the deployable machine, who is the owner of `important`? → **user2**  
- What would the command be to switch to the user `user2`? → `su user2`  
- Now switch to this user `user2` using the password `user2` → **No answer needed**  
- Output the contents of `important`, what is the flag? → **THM{SU_USER2}**

### Task 6 — Common Directories
- What is the directory path that we would expect logs to be stored in? → **/var/log**  
- What root directory is similar to how RAM on a computer works? → **/tmp**  
- Name the home directory of the root user → **/root**  
- Now apply your learning… → **No answer needed**

### Task 7 — Conclusions and Summaries
- Proceed to the next task to continue your learning → **No answer needed**

### Task 8 — Linux Fundamentals Part 3
- Terminate the machine from task 2! → **No answer needed**  
- Join Linux Fundamentals Part 3! → **No answer needed**

---

## Step-by-step Walkthrough (script-ready)

### Task 1 — Introduction
Part 2 builds on Part 1: we’ll connect via **SSH**, level up commands with **flags**, read **man** pages, practice file operations, and learn basic permissions and key directories.

### Task 2 — Accessing Your Linux Machine Using SSH
1. Click **Start Machine** to deploy the target VM and note its **IP** at the top of the room.  
2. Click **Start AttackBox** to launch the in-browser Ubuntu machine.  
3. SSH basics: encrypted remote shell requiring an IP + valid creds. For this room:  
   - **Username:** `tryhackme`  
   - **Password:** `tryhackme`
4. Open Terminal on the AttackBox and connect:
   ```sh
   ssh tryhackme@MACHINE_IP
   ```
   - Type `yes` to trust the host on first connect.  
   - Type the password (no visual feedback is normal).  
   - You’re now on the **remote** machine (e.g., `tryhackme@linux2`).

### Task 3 — Introduction to Flags and Switches
- Flags change default behavior:
  ```sh
  ls          # default view
  ls -a       # include hidden entries
  ls --help   # quick options overview
  man ls      # full manual; Down to scroll, q to quit
  ```
- Useful: `-h` (human-readable sizes).  
- Q&A mapping: **down**, **-h**.

### Task 4 — Filesystem Interaction Continued
Create, remove, copy, move, and identify file types:
```sh
touch note                  # create file
mkdir mydirectory           # create directory
rm note                     # remove file
rm -R mydirectory           # remove directory recursively
cp note note2               # copy
mv note2 note3              # move/rename
file note                   # detect real file type
```
- Full paths are fine everywhere (no need to `cd` first).
- Q&A mapping: `touch newnote`, **ASCII text**, `mv myfile myfolder`, **THM{FILESYSTEM}**.

### Task 5 — Permissions 101
Read long listings and understand owners/groups/permissions:
```sh
ls -lh
# -rw-r--r-- 1 owner group size date file
```
- Triplets: owner / group / others → `r` read, `w` write, `x` execute.
- Switching users with `su`:
  ```sh
  su user2        # switch (stay in current dir)
  su -l user2     # full login shell (lands in /home/user2)
  ```
- Read flags once you have access:
  ```sh
  cat important
  ```
- Q&A mapping: **user2**, `su user2`, **THM{SU_USER2}`**.

### Task 6 — Common Directories
- `/etc` — system configuration (`sudoers`, `passwd`, `shadow`).  
- `/var` — variable app/service data; logs in `/var/log`.  
- `/root` — root user’s home directory.  
- `/tmp` — volatile scratch; cleared on reboot; world-writable.  
- Q&A mapping: **/var/log**, **/tmp**, **/root**.

### Task 7–8 — Wrap-up
Terminate the Task 2 machine and continue to **Linux Fundamentals Part 3**.

---

## Commands Quick Reference

**SSH**
```sh
ssh tryhackme@MACHINE_IP
```

**Help & Manuals**
```sh
<cmd> --help
man <cmd>      # Down to scroll, q to quit, / to search
```

**Files & Dirs**
```sh
ls        ls -a     ls -lh
pwd       cd <dir>  cd ..
touch <f> mkdir <d>
rm <f>    rm -R <d>
cp <src> <dst>
mv <old> <new>      # move/rename
file <f>            # real file type
```

**Search**
```sh
find -name "*.txt"     # quote globs
grep "THM" access.log
wc -l access.log
```

**Users**
```sh
whoami
su user2
su -l user2
```

---

## Mini-Glossary (2025)
- **SSH:** Secure, encrypted remote shell (`ssh user@ip`).
- **Flag/Switch:** Option modifying command behavior (e.g., `-a`, `-h`).
- **man page:** Built-in documentation (use **Down**, `q`, `/`).
- **`file`:** Tells you what a file actually is (don’t trust extensions).
- **Permissions string:** `-rw-r--r--` → owner/group/others rights; leading `d` = directory.
- **`su` vs `su -l`:** Switch user vs full login shell with that user’s environment.

---

## 2025 Notes & Tips
- Confirm where you are before destructive actions:
  ```sh
  whoami && hostname && pwd && ls
  ```
- Prefer human-readable flags where available:
  ```sh
  ls -lh   du -h   df -h
  ```
- Quote patterns to avoid premature shell expansion:
  ```sh
  find -name "*.log"
  ```
- Be cautious with `rm -R`; double-check with `pwd`/`ls`.
- For a “real” session after `su`, use `su -l targetuser`.
- Habit loop: **pwd → ls → act** (keeps you oriented).

---

## Next Steps
- Terminate your Part 2 VM (Task 2 machine).
- Jump to **Linux Fundamentals Part 3** on TryHackMe.

---

## Attribution
- Room content and challenge structure © TryHackMe.  
- Cheat sheet & formatting by **EchoLynx** (2025).
