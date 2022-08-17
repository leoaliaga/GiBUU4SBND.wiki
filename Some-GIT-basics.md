(For committing a new or modified file to the remote repository)

## Getting the code from the remote repository:
<pre>
git clone https://github.com/leoaliaga/GiBUU4SBND GiBUU4SBND
</pre>

## Local Workflow:

There are three stages in the local workflow: the working directory, the staging area and the HEAD. 

* Adding a file from the working directory to the staging area
<pre>
git add [file name]
</pre>
You can add many files or everything (using *)

* Removing a file in the staging area
<pre>
git rm [file name]
</pre>

* Committing a new/changed/removed file to the local HEAD:
<pre>
git commit -m "commit log"
</pre>

## Pushing changes to the remote repository:

Run:
<pre>
git push origin master
</pre>

## Updating:

If you want to update your local repository:
<pre>
git pull
</pre>

## Repository history:

You can get the repository history by running:
<pre>
git log
</pre>

## Working with branches:

Create and push your branch:
<pre>
git checkout -b [branch_name]
git push origin [branch_name]
</pre>

Move to a branch or tag:
<pre>
git checkout [branch_name or tag name]
</pre>

List branches and know which branch you are:
<pre>
git branch
</pre>

List all available tags:
<pre>
git tag
</pre>

Commit to your branch:
<pre>
git [add and commit as usual] 
git push origin [branch_name]
</pre>
