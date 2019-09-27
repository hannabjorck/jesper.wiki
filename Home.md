Welcome to the jesper wiki!

The basic commands to use git in a simple workflow:


## Get the latest changes
Enter the repository's root directory, then

``` git status ```

To get a feeling for what is going on, then if nothing has happened and you want to get access to latest changes, do

``` git pull ```

That's the basics!


## Push local changes to the common repository at github

Always do git status between every command

``` git status ```

Then add the recent modified files to be part of the next commit

``` git add <filename> ```

or if you want to add all changed files in the repo

``` git add * ```

Then make a commit out of the changed files added

``` git commit -m"message telling what has changed" ```

Then check if anything has happened elsewhere in the repo while you were occupied changing your files

``` git pull ```

Usually nothing has happened, but in any case it should now be ok to do a push

``` git push ```

So now all changes should be on github and accessible for all other users of that repo.




