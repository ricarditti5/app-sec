# Introduction

This is the level 13 of Overthewire labs to pratice my skills.

## Challenge
[Bandit-Level 13 --> Level 14](https://overthewire.org/wargames/bandit/bandit14.html)



## What I do in this level?
- I use this comand line to get in the server.
 ````bash
 ssh -p 2220 bandit13@bandit.labs.overthewire.org
 ````
- `scp -P 2220 bandit13@bandit.labs.overthewire.org:/home/bandit13/sshkey.private .`-run in local pc to get the sshkey
- `chmod 600 sshkey.private`-run in local pc
- `ssh -i sshkey.private -p 2220 bandit14@bandit.labs.overthewire.org`-run in local pc
## What I learn in that level of bandit?
- How to send files in remote server to my local pc
- ssh comand can be used with another method, without using password after put the name and the host of the server