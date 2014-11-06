##### Introduction
Git is a revision control system, a tool to manage your source code history.
GitHub is a hosting service for Git repositories. *[Source](http://stackoverflow.com/questions/13321556/difference-between-git-and-github)*

Git is a version control system; think of it as a series of snapshots (commits) of your code. You see a path of these snapshots, in which order they where created. You can make branches to experiment and come back to snapshots you took.
GitHub, is a web-page on which you can publish your Git repositories and collaborate with other people. *[Source](http://stackoverflow.com/questions/11816424/understanding-the-basics-of-git-and-github)*

##### Hands On
Create your account on [GitHub](https://github.com/) and login to your account. 
Next you can create a test repository by clicking on 'New Repository' button. Provide repository name and/or description on the next page. Please ensure you select 'Public' and 'Initialize this repository with a README' option before creating a repository. 

Once the repository is created, you can view it in your user homepage in 'Repositories' tab. 
There are several link towards the right side of the page, notice 'Issues' and 'Wiki' section. This is where you will see the most recent discussions and information about the team or products.

###### Moving to the most important GIT commands:
```
mkdir GitTestRepo
cd GitTestRepo
git clone [url]
```
Please enter the url of the repository you created in GITHUB account. This can be found in the right hand panel of the repository page. 

Please note that clone is a one time execution command, later to update the local repository, please use the command 
``` 
git pull 
```
This will sync the files from online repository.

Next create a file 'doc1' in GitTestRepo folder. To add new/existing files like text/image/other files from local GitTestRepo folder to repository: 

```
git status
git add --all
git commit -am [message]
git push
git status
```

Please note, steps **add,commit & push** are mandatory and needs to be executed in the same sequence for uploading files in Git Repository.
Refer [link1](https://www.atlassian.com/git/tutorials/syncing/git-push), [link2](http://git-scm.com/book/en/v2/Getting-Started-Git-Basics) for more details on these Git commands.

Some more useful commands:
```
git log: to view all the previous commits
git reset: restores until previous commit
git checkout [commit id]: restores until the commit specified, this is generally not used/recommended
```
### Issues & Wiki
There are several link towards the right side of the Repository page, notice 'Issues' and 'Wiki' section. This is where you will see the most recent discussions and information about the team or products.

### Markdown
  In order to create Wiki pages, one needs to be familiar with the Markdown notations. Refer to the [link](https://github.com/ankita55/First_Test_Repo/blob/master/img1.png) for most common notations and their usages. You could explore more Wiki pages and observe their notations in Edit mode. Create your own sample wiki page using these notations for practice.