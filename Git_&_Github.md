# Git & Github

## Git
Git is a version control system to track changes in the code over time.
It is basically the drafting board for developers.

As we keep building the code, we can keep track of the changes in the code, helping us to track down progress, bugs, features, etc.

Git repository is the folder in which all the project's folder and history of the repository is stored.

## Github
Github is a hosting platform owned by Microsoft, to host our git repositories on the cloud so that we can share and collaborate our git repo.  
While git allows us to work our own git repo and keep track of the changes, github allows us to get other people's git repo (git clone), edit other people's code (pull requests), and much more.

## Branches
As we build code, we may want to add a feature.  
Instead of doing the work on the main code, we can take a copy of the code and start working on the code to add a feature without affecting the original code.   
Once the feature is added, after testing, we can merge the changed code to our original code.

The process of creating a separate branch of code to add or test new features to the code without affecting the original code is called "Git Branching".

One of the important commands of git is "git commit".  
Essentially what this command does is, it creates a "snapshot" of the current state of the code which are ready to be "commited".

## Implementation:
* Let me demonstrate a tiny git workflow which will walk us through essentially what the git is capable of.

Say I created a file called "Test_Folder". To convert the regular folder into a git repo, we use the command "git init".  
This adds a hidden folder called ".git" which stores all the bin folder needed to handle git functionalities.

![alt text](images/Screenshot%202026-09-11%20at%2014.03.26.png)

If we look at the status of the git repo using the command "git status",

![git status image](images/Screenshot%202026-09-11%20at%2014.06.24.png)

There is nothing to commit to, since there are no files in the repo yet.
So we add a file named "main.py" to our repo. The python file has this simple code inside it.

![main.py original code](images/Screenshot%202026-09-11%20at%2014.12.11.png)

We have now made a change to the repo by adding a new file.
Since this is the first commit we are going to make to this repo.  
Before commit, we need to add this to our commitable file folder (staged files) using "git add ." which indicates to git that all files inside the folder is ready to be commited.  

![git add command](images/Screenshot%202026-09-11%20at%2014.19.00.png)

Now I am going to commit this with a message "Initial Commit". The command looks like (git commit -m "Initial Commit").

![git commit command](images/Screenshot%202026-09-11%20at%2014.20.24.png)

Now lets implement branching.  
To branch from the status we are currently in, we use a command "git branch [branch name]". 
Lets branch the code to change what is printed inside the foo_bar() function.  
I will call the branch "print_change".  
To switch to the new branch, use the command "git switch [branch name]".  
I switch to the print_change branch, and change the print statement. This is the code from the print_change branch:
![branch code change](images/Screenshot%202026-09-11%20at%2014.29.05.png)

Now I commit this code with a message "Branch Code Change".

![Branch Code Commit](images/Screenshot%202026-09-11%20at%2014.32.12.png)

Now lets make changes to the original branch (master) too. I do this by the command "git switch master".  
I will change the print statement to "Original Code".  
This is the code change in the master code:  
![Master Code Change](images/Screenshot%202026-09-11%20at%2014.35.36.png)

Now I do the same "git add ." and commit. I will commit with the message "Original Code Change".

Now to display the branch, we can use "git log" which shows the log of each branch.

This is the log of master branch:
![master branch log](images/Screenshot%202026-09-11%20at%2014.41.06.png)

This is the log of print_change branch:
![print_change branch log](images/Screenshot%202026-09-11%20at%2014.42.54.png)

Now let's demonstrate conflict resolution.  
Let's merge master and print_change branches. Since these two branches is trying to achieve two different functionality to the same function, this causes ambiguity on which functionality should be accepted to the merged code.
Let's try to merge these two to see what happens.

![conflict command](images/Screenshot%202026-09-11%20at%2014.50.48.png)

As shown, it points our the conflict in the code which stopped the automatic merging process.

To resolve this, git marks the places of conflict in our code.  
This is our code on the master branch after the conflict error message.  

![conflict code](images/Screenshot%202026-09-11%20at%2016.38.39.png)

We choose the desired code ourselves to fix the conflict.  
After fixing the conflict, we can commit without any problem.

This is the whole log of sequence of actions happened:

![Full log](images/Screenshot%202026-09-11%20at%2016.43.03.png)

## Implementation of Pull Requests and Code Review

Pull requests is a feature of Github to ask permission from the owner of the repository to merge your modified code from their original code.  
Say a coder has a repo on Github which is public. I can clone the code to my device locally, make changes like adding features or fixing bugs on a branch of the repo, then do pull requests, which then indicates the owner of the repo, where they can review the code changes (Code Review) and decide whether or not to incorporate the changes.

I have a repo on Github called Pull_Request_Testing where it has a single file called main.py.  

![Git Repo Page](images/Screenshot%202026-09-14%20at%2012.59.52.png)
It has a very simple code:
```python3
print("This is a blank code")
```

Now lets add a simple functionality. To first bring the github repo to my local device, I have to clone it.
The command is "git clone [URL_Name]".

![git clone command](images/Screenshot%202026-09-14%20at%2013.03.33.png)

We now have the repo on our local device. Now I create a new branch called "new_feature" to make my changes onto it. Then I switched to it.

![git branch](images/Screenshot%202026-09-14%20at%2013.12.12.png)

Now I make a change so the main.py now looks like this:
```python
def new_feature():
    print("This is the new feature")
print("This is a blank code")
```

I have made the changes I wanted. I staged the changes and commited it. 

I now want to push this branch to the repo using: 

![git push command](images/Screenshot%202026-09-14%20at%2013.18.46.png)

Now the push is done. When I go back to my github repo, I find this:

![github pull request notif](images/Screenshot%202026-09-14%20at%2013.22.20.png)

When I click "compare & pull request", I see the changes in my code like this:

![git repo changes](images/Screenshot%202026-09-14%20at%2013.26.08.png)

After reviewing the changes, I can hit "Create Pull Request".

Then we are indicated whether we had code conflicts or not. Finally we are allowed to merge the pull request.

![merge pull request notif](images/Screenshot%202026-09-14%20at%2013.28.33.png)

After pull request is merged, the final code looks like this:

![final code](images/Screenshot%202026-09-14%20at%2013.30.59.png)

Successfully implemented pull requests and code review!