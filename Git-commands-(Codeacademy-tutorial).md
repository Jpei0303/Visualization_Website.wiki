Basic structure of Git:
1) Working directory: area where you make changes to the files (add/delete stuff)

2) Staging area: bring changes here

3) Repository: changes are saved into the repository as 'commits'

Basic commands:

git init 
-means initialize, creates new Git Repository 

git status
-checks contents in the Working Directory and Staging Area 

git add filename (filename = name of actual file)
-add file from Working Directory to Staging Area 

git diff filename (filename = name of actual file)
-show the differences to a file between the Staging Area and Working directory 

git commit -m "message" (message = present tense, description of edits, need quotation mark)
-permanently store changes in Staging Area into Repository 

git log
-commits stored chronically in Repository, can be viewed through this command 
-shows SHA (40-character code) to identify the commit, shows commit author, shows date/time of the commit, shows commit message 

Part 2: (commands for undoing changes)

git show HEAD (HEAD commit = the commit you're currently working on)
-shows everything the git log shows for the HEAD commit, plus all the file changes made 

git checkout HEAD filename (filename = name of file)
-restore your file in the Working Directory to look exactly as it was before your latest commit (i.e. discard changes in the working directory)

git add filename_1 filename_2 (name of files)
-can add multiple files at the same time (not just 2) to the Staging Area, these file edits will belong to the same commit 

git reset HEAD filename
-reset file in Staging Area, this is used if an error is made and you accidentally added the error in the Staging Area, this command will undo the error and not include it in the commit

git reset SHA (SHA = first 7 characters of the 40-character SHA code) 
-the commits after the one you reset to will be gone, HEAD commit is now the commit you reset to

Part 3: (Git branching)






