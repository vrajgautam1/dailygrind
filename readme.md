commands used in this project:

terminal used: windows powershell 

ni filename : creates new file 
mkdir: creates new folder 
cd: change directory
ls: list all files in the current directory

Lab 1: Project Kickoff

git init: initializes a new git repository
git config user.name : sets the user name
git config user.email : sets the user email
git config --ls : lists all the git configurations

git add .: to add files to the staging area
git commit -m "message": to commit the changes (this is like a picture that we captured of our project at a certain point in time)
git log: to see the commit history

Lab 2: Daily Workflow & Inspection
git rm --cached filename: to remove a file from the staging area when there is no head commit
git reset --hard HEAD: to reset the staging area to the last commit
git restore --staged filename: to remove a file from the staging area when there is a head commit
git restore --staged . : to remove all files from the staging area when there is a head commit