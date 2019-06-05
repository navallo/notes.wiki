```
navallo@KAMIBOAT:~/code$ git clone --recurse-submodules git@github.com:umass-amrl/CS603_Particle_Filter.git
Cloning into 'CS603_Particle_Filter'...
git@github.com: Permission denied (publickey).
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.

navallo@KAMIBOAT:~/code$ sudo apt-get install git

navallo@KAMIBOAT:~/code$ ls -al ~/.ssh
total 4
drwx------ 1 navallo navallo  512 Jul  3  2018 .
drwxrwxrwx 1 navallo navallo  512 Feb 11 09:38 ..
-rw-r--r-- 1 navallo navallo 1168 Feb 11 13:16 known_hosts

```
### Need a key
referring to  
https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/#platform-windows

```

navallo@KAMIBOAT:~/code$ ls -al ~/.ssh
total 4
drwx------ 1 navallo navallo  512 Jul  3  2018 .
drwxrwxrwx 1 navallo navallo  512 Feb 11 09:38 ..
-rw-r--r-- 1 navallo navallo 1168 Feb 11 13:16 known_hosts

navallo@KAMIBOAT:~/code$ ssh-keygen -t rsa -b 4096 -C "zengzhh6@live.com"
Generating public/private rsa key pair.
Enter file in which to save the key (/home/navallo/.ssh/id_rsa):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/navallo/.ssh/id_rsa.
Your public key has been saved in /home/navallo/.ssh/id_rsa.pub.
The key fingerprint is:
......
The key's randomart image is:
......


navallo@KAMIBOAT:~/code$ eval "$(ssh-agent -s)"
Agent pid 920
navallo@KAMIBOAT:~/code$ ssh-add ~/.ssh/id_rsa
Enter passphrase for /home/navallo/.ssh/id_rsa:
Identity added: /home/navallo/.ssh/id_rsa (/home/navallo/.ssh/id_rsa)
navallo@KAMIBOAT:~/code$ sudo apt-get install xclip
Reading package lists... Done
Building dependency tree
Reading state information... Done
The following NEW packages will be installed:
  xclip
0 upgraded, 1 newly installed, 0 to remove and 255 not upgraded.
Need to get 17.5 kB of archives.
After this operation, 52.2 kB of additional disk space will be used.
Get:1 http://archive.ubuntu.com/ubuntu bionic/main amd64 xclip amd64 0.12+svn84-4build1 [17.5 kB]
Fetched 17.5 kB in 1s (20.7 kB/s)
Selecting previously unselected package xclip.
(Reading database ... 60542 files and directories currently installed.)
Preparing to unpack .../xclip_0.12+svn84-4build1_amd64.deb ...
Unpacking xclip (0.12+svn84-4build1) ...
Setting up xclip (0.12+svn84-4build1) ...
Processing triggers for man-db (2.8.3-2) ...
navallo@KAMIBOAT:~/code$ xclip -sel clip < ~/.ssh/id_rsa.pub


```
After you generate a key, you need to add it to GitHub account.  
referring to  
https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/#platform-windows


### try again
```
navallo@KAMIBOAT:~/code$ git clone --recurse-submodules git@github.com:umass-amrl/CS603_Particle_Filter.git
Cloning into 'CS603_Particle_Filter'...
remote: Enumerating objects: 45, done.
remote: Counting objects: 100% (45/45), done.
remote: Compressing objects: 100% (32/32), done.
remote: Total 45 (delta 18), reused 32 (delta 9), pack-reused 0
Receiving objects: 100% (45/45), 41.52 KiB | 1.60 MiB/s, done.
Resolving deltas: 100% (18/18), done.
Submodule 'src/shared' (git@github.com:umass-amrl/amrl_shared_lib.git) registered for path 'src/shared'
Cloning into '/home/navallo/code/CS603_Particle_Filter/src/shared'...
Warning: Permanently added the RSA host key for IP address '192.30.253.112' to the list of known hosts.
remote: Enumerating objects: 76, done.
remote: Counting objects: 100% (76/76), done.
remote: Compressing objects: 100% (55/55), done.
remote: Total 76 (delta 36), reused 56 (delta 19), pack-reused 0
Receiving objects: 100% (76/76), 30.10 KiB | 106.00 KiB/s, done.
Resolving deltas: 100% (36/36), done.
Submodule path 'src/shared': checked out 'bf3108b9863660e1ab8b63ee1045f9cb5668d318'
navallo@KAMIBOAT:~/code$



```