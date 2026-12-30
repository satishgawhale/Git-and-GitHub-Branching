Git Branching 🌿
A branch is an independent line of development in a Git repository.
Imagine you're developing an application. Your main application is working properly, but now you need to add:
•	Login functionality
•	Payment functionality
•	User registration
You don't want to experiment directly on the main application. Instead, you create separate branches.
For example:
              main
                |
        ┌───────-|
        |                |
   feature    payment
        |                |
    Feature.ext   payment.txt

git branch
* main
git branch -a
* main
  remotes/origin/main
main is your local branch. origin/main represents the remote-tracking branch on GitHub.
touch main.txt
echo “This is my main branch” > main.txt
Make a commit and updated on Github repo.

Create your first branch
First, make sure you're on main:
git branch feature or git branch -c feature 
git branch -a
* main
  remotes/origin/main
  feature
git switch feature
git branch -a
 main
  remotes/origin/main
*  feature
touch feature.txt
echo “This is my feature branch” > feature.txt
Make a commit and updated on Github repo.

Create your second branch
Now create and switch to the new branch:
git switch -c payment
git branch -a
Expected output:
* payment
  main
  feature  
  remotes/origin/main
echo "This is my payment branch" > payment.txt
Make a commit and updated on Github repo.
Switch back to main
git switch main
ls
You should see your original project files, such as:
main.txt
Notice that feature.txt and payment.txt is not present on main.
Why? Because you created and committed feature.txt and payment.txt on feature and payment respectively, not on main.
Switch back to the feature branch:
git switch feature
ls
You should see feature.txt and main.txt files only.
This is one of the most important concepts in Git branching: each branch points to its own version of the project's history.
Understand git switch and git checkout
Both commands can switch branches.
Command	Meaning
git switch main	Switch to main
git switch feature-login	Switch to login branch
git switch -c feature-test	Create and switch
git checkout main	Older way to switch
git checkout -b feature-test	Older way to create and switch
git checkout is still supported, but git switch is clearer when your goal is branch switching.
Delete a branch
Git provides two common branch deletion commands.
Safe deletion:
git branch -d branch-name
Git deletes the branch only if it considers its changes safely merged.
Force deletion:
git branch -D branch-name
This forces deletion even if the branch contains unmerged work. Be careful: you can lose the convenient branch reference to commits that haven't been merged.
You cannot delete the branch you're currently using. Switch to another branch first.
View all branch history
git log --oneline --graph --all
Push a branch to GitHub
So far, your branches exist only on your computer.
To publish the login branch to GitHub:
git push -u origin feature-login
To publish the payment branch:
git push -u origin feature-payment
The -u option sets the upstream tracking relationship, making future pushes and pulls easier.
You can then open your GitHub repository and view the branches using its branch selector.
13. Common Git branching interview questions
Q1. What is a Git branch?
A branch is an independent line of development that allows developers to work on features or fixes separately.
Q2. What is the default branch in a Git repository?
Usually main, although the default branch name can be configured.
Q3. How do you create a new branch?
git branch feature-login
Q4. How do you create and switch to a branch in one command?
git switch -c feature-login
Q5. Difference between git branch and git switch?
•	git branch manages and lists branches.
•	git switch changes the currently active branch or creates and switches to a new one.
Q6. Difference between local and remote branches?
A local branch exists in your local repository. A remote-tracking branch represents the state of a branch on a remote repository, such as GitHub.

