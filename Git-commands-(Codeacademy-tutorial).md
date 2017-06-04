1) Working directory: area where you make changes to the files (add/delete stuff)

2) Staging area: bring changes here

3) Repository: changes are saved into the repository as 'commits'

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



