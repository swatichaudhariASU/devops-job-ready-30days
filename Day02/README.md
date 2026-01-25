Linux :

1) Linux Important Folders (File System Basics) 
/home	 -My personal files and folders (main working area)
/etc	 -System configuration files
/var/log -System and application log files
/tmp	 -Temporary files
/usr	 -Installed programs and libraries

2) Linux Navigation Commands
pwd	    -Shows current location (path)
ls	    -Lists files and folders
cd foldername	-Moves into a folder
cd ..	-Goes back one folder
cd ~	-Goes to home directory
clear	-Clears the terminal screen

3) Create and Manage Files/Folders 
mkdir foldername	    -Creates a new folder
touch filename	        -Creates an empty file
cp source destination	-Copies a file
mv old new	            -Moves or renames a file/folder
rm filename	            -Deletes a file
rmdir foldername	    -Deletes an empty folder

4) Read File Content Commands
cat file	    -Shows full file content
less file	    -Scrolls through file content
head file	    -Shows first 10 lines
tail file	    -Shows last 10 lines
tail -f file	-Shows live updates (real-time logs)


5) Search Text Inside Files using grep

grep is used to search specific text in logs or files.
Examples:
grep "Line2" logs/app.log
grep "New" logs/app.log



Git:::::::
Step 1: Check what changed (Status)
git status

Step 2: Add changes (Stage)
git add 
This adds all new/changed files.
(If you want only one file add:)
git add Day02/README.md

Step 3: Commit with message(This saves your changes locally.)
git commit -m "Day 2: Linux basics notes and practice"

Step 6: Push to GitHub( Your Day02 will be uploaded to GitHub.)
git push
