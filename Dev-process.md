# Development process
## Why write a dev process wiki page ?
We expect people to come and go on this project depending on their work commitment and their preferences regarding the features being developed. We are starting to have a good number of alumnis and while not all of them will participate, we expect to have a decent number of contributors giving us a hand on Bastet.
***
## The Process
### Step 1 : check what needs to be done on the project board !
Sounds pretty stupid but hey, better safe than sorry. 
If you are starting on this project here on github because you read on the slack about a certain feature you are interested in, check the project board to see what needs to be done about it. Don't rush into writing some code, someone else might already be on it, and this info will be found on the project board ! Furthermore you will be able to pinpoint where the priority is regarding the project needs.

Assign a story to yourself so that everybody knows that you're on the case !

If you ever have a doubt regarding something on the project board or find that it is not up to date, please contact [Ludovic](https://github.com/LudovicYOL) or [Eshane](https://github.com/eshraw).

### Step 2 : clone the repo (or rebase it)
[How to clone a bounty hunt.. a github repo](https://help.github.com/articles/cloning-a-repository/). You may have the rights to edit master directly but don't. To quote the wise words of Uncle Ben "With great power comes great responsibility". So we need to have a master's clone localy to work on. Yes we don't have to overprocess everything but we do need to be extra clean regarding our workflow since we will be working asynchronously. And we do need to be extra extra clean regarding the codebase since people might come and go on the project (cf : [Why](#why-write-a-dev-process-wiki-page-)) and commiting on master without asking might create conflicts for people working on their clone. 

### Step 3 : code
* Story from the project board ? ✅ 
* A clone/rebase from master to work on ? ✅ 
* Your favorite coding setup ? ✅ 

Well mate, you're ready to go ! Nothing much to add here 🐱 

### Step 4 : branch it and ask for a pull
Okay so what you have been working on is running on your set up. Time to merge it into master **BUT** one does not simply merge into master ! 
What then ? You need to create a branch and a pull request first !
Don't know how ? Here, follow the first part of this [tutorial](https://yangsu.github.io/pull-request-tutorial/). Once you have opened your pull request (PR), please notify the Bastet channel on Slack. That way someone will take charge of the peer review and validation needed to merge into master without risk.

Once again, no direct commit to master, no merge of a PR without a review first. We keep it clean and we do it right.

Regarding Pull Request name & description convention : 
* Always use the ticket number and name as the PR name
* If you input a description regarding what needs to be double checked, please be thorough

### Step 5 : rinse and repeat !
Well, your fork has now been merged with master or maybe it is pending approval, so what's next ? Well back to step 1 and here we go again : 
1. Check the project board and assign yourself a story
2. Rebase master to work
3. Code
4. Open a pull request