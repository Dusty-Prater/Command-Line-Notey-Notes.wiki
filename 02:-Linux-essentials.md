#

# Safe file names and project directory layout

## Good names for files and directories

Complicated names of files and directories can make your life painful when working on the command line. Here we provide a few useful tips for the names of your files and directories.

* Only use letters, numbers, and/or underscores `_`. All other characters are designated for different functions. 

* Don't use spaces between words. Instead use `_`

* It is best to use all lower case letters since most operating systems are case insensitive and therefore unable to distinguish between `thesis` and `Thesis` in the same directory.

* You can either make very descriptive file names or simplified names with really good documentation. 

## Directory Layout

When I do any analysis,  I like to have a directory for the project and then two main folders within `raw_data` and `analysis`. Within `analysis`, I number each step of my process so we can keep track of what all we did. 

# Navigation and locations

# Listing files and using wildcards

The `ls` command is used to show what all exists in a given directory. For instance, we can see all the different lab directories or all the files in my directory. Also, note that it lists things in alphabetical order.

```{bash}
[dprater6@rockylogin ~]$ ls
myfolder  testfile.txt
```
Note, you can peek into different folders if you use `ls /folder_path`. 

```{bash}
[dprater6@rockylogin ~]$ ls /projects
appex         DBlab           gavrilab      mathenylab   salab
armsworthlab  eeb             gilchristlab  nimbios      suissalab
blumlab       feffermanlab    herbarium     omearalab    utk
bsf           fitzpatricklab  jstratt7      rocky_admin
budkelab      fordycelab      kivlinlab     rocky_build
```



### ls Helpful Hints

`ls` has lots of interesting and useful "flags" that can be beneficial for reading the contents of a directory. Here are some of the most common and useful.

-   `ls -F`: This adds characters to the end of your objects within a folder so you can see what it is.
    -   a trailing `/`indicates that this is a directory
    -   `@` indicates a link
    -   `*` indicates an executable
-   `ls -l`: This makes a long listing format, showing not only the file/directory names but also additional information, such as the file size and the time of its last modification. Useful, but can be hard to read.
-   `ls -h`: This makes the objects "human friendly", by rounding numbers and the like. It is often used with the `-l` flag.
-   `ls -t`: This sorts by modification time (the 'mtime' in the inode), newest first.
-   `ls -r`: This flips the alphabetical order of ls. It can be used with other flags to reverse that specific ordering (e.g: `ls -rt` shows the most recently edited object).
-   `ls -a`: This shows **everything** including hidden files in a directory.
-   `ls -s`: This shows us the size of everything in our directory. **Note**: that if we do `ls -S` then it will sort everything by size.

While most use `ls` to explore the present working directory, you can also look at other directories without switching them. Note you have to be far enough back in the folder tree to look at them. For instance, `ls -F eeb`.

Some flags also have a long version, so you don't have to remember a bunch of random flags. (e.g. `ls -h` can also work as `ls --human-readable`).

```{bash}
[dprater6@login1 ~]$ ls --human-readable 
epp_622  shell-lesson-data  shell-lesson-data.zip  test_folder
[dprater6@login1 ~]$ ls -h
epp_622  shell-lesson-data  shell-lesson-data.zip  test_folder
```

### ls Combining Flags

Sometimes, you just want to know whats going on completely and want to do it in one complete action. We can do that by just adding the letters after our flag. For example, let's look at the types of objects (`-F`), relevant info on permissions and size (`-l`), hidden files (`-a`), and make it readable for humans (`-h`).

```{bash}
[dprater6@login1 ~]$ ls -Flah
total 628K
drwx------    5 dprater6 tug2106 4.0K Aug 20 15:21 ./
drwxr-xr-x 4123 root     root    100K Aug 21 20:46 ../
lrwxrwxrwx    1 dprater6 tug2106   43 Apr  6 10:32 .apptainer -> /lustre/isaac24/scratch/dprater6/.apptainer/
-rw-------    1 dprater6 tug2106 1.2K Aug 20 16:02 .bash_history
-rw-r--r--    1 dprater6 tug2106   18 Apr  6 10:32 .bash_logout
-rw-r--r--    1 dprater6 tug2106  141 Apr  6 10:32 .bash_profile
-rw-r--r--    1 dprater6 tug2106  376 Apr  6 10:32 .bashrc
lrwxrwxrwx    1 dprater6 tug2106   39 Apr  6 10:32 .conda -> /lustre/isaac24/scratch/dprater6/.conda/
lrwxrwxrwx    1 dprater6 tug2106   41 Apr  6 10:32 .rstudio -> /lustre/isaac24/scratch/dprater6/.rstudio/
lrwxrwxrwx    1 dprater6 tug2106   45 Apr  6 10:32 .singularity -> /lustre/isaac24/scratch/dprater6/.singularity/
drwxr-xr-x    2 dprater6 tug2106   10 Aug 19 14:16 epp_622/
drwxrwx---    4 dprater6 tug2106   65 Jul 24 12:25 shell-lesson-data/
-rw-r--r--    1 dprater6 tug2106 450K Aug 17 20:12 shell-lesson-data.zip
drwxr-xr-x    2 dprater6 tug2106   10 Aug 19 14:09 test_folder/
```

### ls wildcards

Now is probably a good time to introduce wildcards. If you want to look for specifc files on your desktop, you can search for .pdf files. On the command line, we say `*.pdf` for any file that somewhere contains a `.pdf` in its name. The `*` (aka the wildcard) can sub for any string of characters or numbers.

```{bash}
[dprater6@login1 animal-counts]$ ls
animals.csv  final.txt
[dprater6@login1 animal-counts]$ ls *.csv
animals.csv
```
Sometimes, we just want to see the overall file structure of a directory. The `tree` command is very useful for small directories. It displays all the files and subfolders in a given directory. If your directory is too big, just cancel before your screen is overflowed.

```{bash}
.
├── epp_622
├── shell-lesson-data
│   ├── exercise-data
│   │   ├── alkanes
│   │   │   ├── cubane.pdb
│   │   │   ├── ethane.pdb
│   │   │   ├── lengths.txt
│   │   │   ├── methane.pdb
│   │   │   ├── octane.pdb
│   │   │   ├── pentane.pdb
│   │   │   ├── propane.pdb
│   │   │   └── wc_file.txt
│   │   ├── animal-counts
│   │   │   ├── animals.csv
│   │   │   └── final.txt
│   │   ├── animals.txt
│   │   ├── creatures
│   │   │   ├── basilisk.dat
│   │   │   ├── minotaur.dat
│   │   │   ├── notacreature.txt
│   │   │   └── unicorn.dat
│   │   ├── numbers.txt
│   │   └── writing
│   │       ├── LittleWomen.txt
│   │       ├── haiku.txt
│   │       ├── project
│   │       │   ├── data
│   │       │   └── results
│   │       ├── thesis
│   │       │   └── quotations.txt
│   │       └── thesis_2
│   │           ├── draft_version_2.txt
│   │           └── newfile.txt
│   └── north-pacific-gyre
│       ├── NENE01729A.txt
│       ├── NENE01729B.txt
│       ├── NENE01736A.txt
│       ├── NENE01751A.txt
│       ├── NENE01751B.txt
│       ├── NENE01812A.txt
│       ├── NENE01843A.txt
│       ├── NENE01843B.txt
│       ├── NENE01971Z.txt
│       ├── NENE01978A.txt
│       ├── NENE01978B.txt
│       ├── NENE02018B.txt
│       ├── NENE02040A.txt
│       ├── NENE02040B.txt
│       ├── NENE02040Z.txt
│       ├── NENE02043A.txt
│       ├── NENE02043B.txt
│       ├── goodiff.sh
│       ├── goostats.sh
│       └── temp
├── shell-lesson-data.zip
└── test_folder
```


# Creating, copying, moving, renaming, and removing files

## File transfer: `scp` and `rsync`

# Viewing and editing text files

# Pipes, redirects, and loops

# Command troubleshooting checklist