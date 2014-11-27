##### Introduction
Git is a revision control system, a tool to manage your source code history.
GitHub is a hosting service for Git repositories. [Source: [_link_](http://stackoverflow.com/questions/13321556/difference-between-git-and-github)]

Git is a version control system; think of it as a series of snapshots (commits) of your code. You see a path of these snapshots, in which order they where created. You can make branches to experiment and come back to snapshots you took.
GitHub, is a web-page on which you can publish your Git repositories and collaborate with other people. [Source: [_link_](http://stackoverflow.com/questions/11816424/understanding-the-basics-of-git-and-github)]

_Useful link: [GitHub Guide](https://guides.github.com/)_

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
######In mearge issues######
git pull
if there is a merge request
then git add --all 
commit local changes 
git merge FETCH_HEAD
do merge commit
git push
```

```
git log: to view all the previous commits
git reset: restores until previous commit
git checkout [commit id]: restores until the commit specified, this is generally not used/recommended
```
### Mastering Markdown
Markdown is a lightweight and easy-to-use syntax for styling all forms of writing on the GitHub platform.
Please refer the [link ](https://guides.github.com/features/mastering-markdown/) for a complete guide to Markdown syntax and usage.

### Issues & Wiki Sections in a Repository
There are several link towards the right side of the Repository page, notice 'Issues' and 'Wiki'.

##### Issues:
Issues are a great way to keep track of tasks, enhancements, and bugs for your projects. They’re kind of like email—except they can be shared and discussed with the rest of your team. Most software projects have a bug tracker of some kind. GitHub’s tracker is called Issues, and has its own section in every repository.

GitHub’s issue tracking is special because of our focus on collaboration, references, and excellent text formatting. Every issue has a number assigned to it, e.g. #29. It can be assigned to a person to notify and work on it.

One of the more interesting ways to use GitHub Issues is to reference issues directly from commits. Include the issue number inside of the commit message. By prefacing your commits with “Fixes”, “Fixed”, “Fix”, “Closes”, “Closed”, or “Close” when the commit is merged into master, it will also automatically close the issue.

[Source: [_link_](https://guides.github.com/features/issues/)]

##### Wiki:
Wikis on GitHub help you present information about your project in a useful way.

Create your own sample wiki page(MyFirstWiki) using the markdown notations. Style it appropriately.

Refer _[link](https://guides.github.com/features/wikis/)_ for complete details.