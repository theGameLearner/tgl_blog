---
{"dg-publish":true,"permalink":"/all-published-notes/computer-system/software/computer/personal-changes/shell-scripts/terminal-handling/make-a-temp-file-mktemp/"}
---

created: 2026-10-23
updated: 2026-10-23


`mktemp` can be used to create temporary files, which can be used to store data which will be deleted on system restart.

```sh
# # # # # # # # # # # # # # # # # # # # # # # # # # # # # # 
# thegamelearner@thegamelearner-MS-7E12:~$ mktemp         #
# /tmp/tmp.wNeqjTEPDd                                     #
# thegamelearner@thegamelearner-MS-7E12:~$ which mktemp   #
# /usr/bin/mktemp                                         #
# thegamelearner@thegamelearner-MS-7E12:~$                #
# # # # # # # # # # # # # # # # # # # # # # # # # # # # # # 
```

this is useful to create a file and store data from console output:
you might have used an existing file to store outputs from commands like `find`:
```sh
find "/media/thegamelearner/Elements/HardDrive - Data/" -type f -print0 | sort -z | xargs -0 printf "%s\n" > "/home/thegamelearner/Documents/testSh/windows_fileNames.txt"
```

We can replace the existing file `windows_fileNames.txt` to a temp file:
```sh
TEMPFILE=$(mktemp) 
# create a temporary file inside temp folder
find "/media/thegamelearner/Serial, Movies and games/" -type f -print0 | sort -z | xargs -0 printf "%s\n" > "$TEMPFILE" 
# find all files in the provided path and save it in the temporary file
code $TEMPFILE 
# open the temp file generated
```















---

[^1]: 
[^2]: 

