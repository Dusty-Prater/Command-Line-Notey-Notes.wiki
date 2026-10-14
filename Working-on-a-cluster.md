# Getting help and cluster-specific documentation

## Isaac

The High Performance and Scientific Computing (HPSC) group provides robust computational resources for supporting research across the UT campuses. The ISAAC Next Generation (ISAAC-NG) cluster, in production since January 2022, offers a diverse array of compute nodes appropriate for various computational needs.
* ISAAC Documentation: 
     * There is some documentation for the cluster on OIT's website. It is a bit dense and often not too helpful. But there are some good things, so it is worth checking [here](https://oit.utk.edu/hpsc/isaac-open-enclave-new-kpb/). 
     * If you still can't find something, many other universities have more precise or useful documentation about slurm and cluster usage. 


## Rocky

Rocky is a HPC cluster comprised of compute heavy nodes with 40 cores/80 threads and 512GB of ram [rocky], memory intensive nodes with 20 cores/40 threads and 768GB of RAM [moose], and a Ceph storage subsystem [quarrel].

-   Cluster Wiki

    -   Rocky has a wikipedia like page that lists most of the information you need to get your scripts up and running. It can be found [here](https://wiki.nimbios.org/Main_Page).

-   Graham Meetings

     -   Graham Derryberry is the cluster manger. He is more than happy to meet in-person or online to help with anything related to the cluster. You can make many different requests through the website [here](https://graham.nimbios.org/) or make a one-on-one meeting with him [here](https://calendly.com/gderryberry).

-   Cluster Status

    -   You can check the status of the cluster (how many jobs are being run, what cores are being used, etc.) [here](http://rocky-web.nimbios.org/).

## Miscellaneous resources

### VS Code

-   If anyone is having problems with VS Code, one of the OIT admins (George Butler, he’s great to work with!) sent this link that might help: <https://code.visualstudio.com/blogs/2019/10/03/remote-ssh-tips-and-tricks#_proxycommand>

You can see your command history with the `history` command.

```{bash}
    1  ls
    2  pwd
    3  ls -a
    4  cat .bashrc
    5  export EDITOR='nano -w'
    6  export EDITOR='nano export EDITOR='nano -w'
    7  nano -w .bashrc
    8  ls -al
    9  man ls
   10  which ls

```

Get help for a specific command using `man ls`, short for manual.

```{bash}
LS(1)                          User Commands                          LS(1)

NAME
       ls - list directory contents

SYNOPSIS
       ls [OPTION]... [FILE]...

DESCRIPTION
       List information about the FILEs (the current directory by default).
       Sort entries alphabetically if none of -cftuvSUX nor --sort is spec‐
       ified.

       Mandatory  arguments to long options are mandatory for short options
       too.

       -a, --all
              do not ignore entries starting with .

       -A, --almost-all
              do not list implied . and ..

       --author
              with -l, print the author of each file

       -b, --escape
              print C-style escapes for nongraphic characters

       --block-size=SIZE
              with -l, scale  sizes  by  SIZE  when  printing  them;  e.g.,
              '--block-size=M'; see SIZE format below

       -B, --ignore-backups
              do not list implied entries ending with ~

       -c     with -lt: sort by, and show, ctime (time of last modification
              of file status information); with -l: show ctime and sort  by
              name; otherwise: sort by ctime, newest first

       -C     list entries by columns

```

# Connecting to the Cluster

## Basic Connections

### Isaac

For the Isaac cluster, as long as you have a registered account, you can log in via `ssh` and then it becomes like logging into any campus computer. Note: you do not have to be on UT property nor have the VPN.

```{bash}
ssh NETID@login.isaac.utk.edu
```

### Rocky- Putty

To connect to the cluster you need three things,

-   **Host Name**: This is just your UT ID `@rocky.nimbios.org`
-   **Private Key**: This is exclusive to Putty (the translator for the cluster to human). When you made your account you had to make a public and a private key.
-   **Passphrase for the key**: This is a password also chosen at account creation.

With these pieces of information, you can successfully log into Rocky.

First, you need to launch Putty from your computer. It will show a window that is asking for your **Host Name**. For you this is simply `username@rocky.nimbios.org`.

You will be tempted to hit open right away, but that is not the best choice as you need to confirm your identity using the **Private Key** and **Passphrase**. Your Private Key is very important, so don't share it with anyone. Memorize or write down where you store it on your local machine. To use it we need to click on the `SSH` option under `Connection`. We then click on `Auth` and then `Credentials`. You will need to Browse for your Private Key, then hit `Open`. If everything worked properly, you will see this in the Putty window.

```{bash}
Using username "dprater6".
Authenticating with public key "#######"
Passphrase for key "#######":
```

Unlike most text editors, the green bar will not flash. This is a security protocol that helps keep you Passphrase extra secret. Make sure the bar is fully green by clicking on it, then type your Passphrase. If you were successful, you will see a big **ROCKY** logo. Now, let's get started with the cluster basics.

## SSH aliases and `~/.ssh/config`

Log in slightly faster and no need to DUO as many times. One your terminal (before SSHing anywhere), add to `.ssh/config`. I did have AI help me get this set up. Will document more soon.  

```bash
Host sphinx 
	HostName sphinx.ag.utk.edu
	User NETID
	ControlMaster auto
	ControlPath ~/.ssh/socket_%C
	ControlPersist yes
Host isaac
	HostName login.isaac.tennessee.edu
	User NETID
	ControlMaster auto
	ControlPath ~/.ssh/socket_%C
	ControlPersist yes

```
# Environment variables and shell context


# Environment variables and shell context

## Seeing Activity on the Cluster

* Only Isaac and Associated Clusters
  * `htop -u $USER`: shows everything you are currently running on a given server.
  * `htop`: shows everything running on a server
  * Both of these will open up a different panel of a bunch of stats. 
* Rocky and Isaac
  * `ps -u $USER -f`
  * `ps aux | grep "$USER"`: Colorful so better


```{bash}
[dprater6@rockylogin ~]$ ps aux | grep "$USER"
root     3968445  0.0  0.0 157240 10276 ?        Ss   13:59   0:00 sshd: dprater6 [priv]
dprater6 3968451  0.0  0.0  89648  9560 ?        Ss   13:59   0:00 /usr/lib/systemd/systemd --user
dprater6 3968453  0.0  0.0 321068  3172 ?        S    13:59   0:00 (sd-pam)
dprater6 3968459  0.0  0.0 157240  5788 ?        S    13:59   0:00 sshd: dprater6@pts/5
dprater6 3968461  0.0  0.0 237548  5532 pts/5    Ss   13:59   0:00 -bash
dprater6 3970177  0.0  0.0 268636  4120 pts/5    R+   14:06   0:00 ps aux
dprater6 3970178  0.0  0.0 222012  1196 pts/5    S+   14:06   0:00 grep --color=auto dprater6

```
# `screen` and persistent terminal sessions