### Making a branch from master

When working on a Tellus feature or fixing an issue, you should create a new branch off of master. Changes you make on a branch don't affect the master branch, so you're free to experiment and commit changes, safe in the knowledge that your branch won't be merged until it's ready to be reviewed by someone you're collaborating with. The branch name should have your initials and should be descriptive (e.g. "RMH_Global_OCR"), so that others can see who 'owns' each branch and have an idea of what is being worked on.

![Alt Text](https://media.giphy.com/media/mAOn9wVLqN8HPWGlTc/giphy.gif)

	
> **NOTE:**
> Once your branch is created it is important that you regularly "Fetch origin". This command downloads files, commits, and refs from a remote repository into your local repo. Fetching is what you do when you want to see what everybody else has been working on. A Fetch gets the latest updates from origin but doesn't update your local working copy with the changes. After you click Fetch origin, the button changes to "Pull Origin", to then bring the new master changes down to your current branch.

<img src="https://github.com/wood-thilsted/Tellus/blob/WT-RMH-wiki/.github/images/Tellus-branches1.png">

**Commit changes locally**

Once your branch has been created, it's time to start making changes. Whenever you add, edit, or delete a file, you're making a change from the master branch. Thereby making a commit is then saving these changes to your branch locally. This process of adding commits keeps track of your progress as you work on a feature branch. Commits also create a transparent history of your work that others can follow to understand what you've done and why. Each commit has an associated commit message, which is a description explaining why a particular change was made. 

**Push Changes to repository**

Once your changes are recorded in your local repository, the next step is to then **_Push_** these to the remote (online) repository; so that any user can access your changes on your branch if and when needed. 

The benefits of both local and remote repositories is that you can tinker all you like without even being connected to the Internet, and then showcase your finished work on GitHub for collaborative version control. This two step process also makes it easy to have multiple collaborators working on the same project. 
***
### Creating a Pull request for QA

Pull Requests initiate a discussion about your commits. Because they're integrated with the underlying Git repository, the QA-er can see what changes to the code would be merged if they accept your request.  
<br>
At the point where a pull request is made, the relevant Issue can be linked using the Issue number.  
[Click here for more information on Pull requests!](https://github.com/WT-RMH/write-github-script/wiki/Closing-issues-with-Pull-requests) ⭐ 

Once a Pull Request has been opened, the member reviewing your changes may have questions or comments. Pull Requests are designed to encourage and capture this type of conversation and review.

<img src="https://github.com/wood-thilsted/Tellus/blob/WT-RMH-wiki/.github/images/Tellus-branches2.png">

***
### Merging the branch into Master 🥳 

Now that changes have been discussed and verified, it is now time to merge the code into the master branch. Once merged, Pull Requests preserve a record of the historical changes to your code. Because they're searchable, they let anyone go back in time to understand why and how a decision was made.

ProTip
By incorporating certain keywords into the text of your Pull Request, you can associate issues with code. When your Pull Request is merged, the related issues are also closed. For example, entering the phrase Closes #32 would close issue number 32 in the repository. For more information, check out our help article.

<img src="https://github.com/wood-thilsted/Tellus/blob/WT-RMH-wiki/.github/images/Tellus-branches3.png">

