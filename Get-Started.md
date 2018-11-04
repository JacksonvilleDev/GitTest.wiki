## Welcome to the GitTest wiki!

We will use this repository to step through the process of contributing to these projects.

### What you need:
1. github.com account
2. [git installed on your local machine](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) 

    * for Linux Fedora/Red Hat/CentOS type at the command line: 

      >sudo dnf install git-all

    * for Linux Debian/Ubuntu type at the command line: 

      >sudo apt install git-all


    * for Windows I recommend git bash: [This link](https://git-scm.com/download/win) automatically downloads the most recent version
   * For Mac type at the command line : 
      > git --version

### Clone repository to your local machine:
1.  Choose a location/directory you want to clone the repository into, and move into it.  You can make a new directory with the mkdir command, change directories with cd. For example:

      >mkdir ~/PyWork

      >cd ~/PyWork

   Here we changed to a directory name "PyWork" which was created within the home directory

2. type the command

      >git clone https://github.com/JacksonvilleDev/GitTest.git

      This imports the repository and all of the related information into your directory. Move into the repository by typing:

      >cd GitTest

      You can view the contents of the directory by 

      >ls

### Make a branch


1.
      By default you will be on a local copy of the master branch after you have cloned.  
      You can see the branch you are on by the command:

     >git branch

     or

     >git branch -a

2.   The branches without the remotes/origin are local branches.  To work in a different branch e.g. 
     "testbranch" use the git checkout command.

      >git checkout -b testbranch origin/testbranch

      This creates a local copy (testbranch) of the branch that is  kept on github (origin/testbranch).  
      It also links the local copy to the github branch, so when you commit and push changes made in the local
      branch the original github version is updated.  If you have already created the local branch, you can 
      change branches by just

      >git checkout _branchname_

      e.g.

      >git checkout testbranch

### Making changes and updating branches
   1. After modifying files you can view status of your local repository by 

      >git status

   2. To track changes to your files type

      >git add _file1_ _file2_  _file3_

   3.  Commit these changes to your local repository with

      >git commit -m "This is message about the changes made"

   4.  Update the upstream repository by pushing your commits with

       >git push

       You will probably be prompted for your Github username and password.

### Miscellaneous

-Git has a lot more commands than listed here.  Generally the help docs are useful just type

>git help

-To ensure your local repository is up to date whenever starting a session you should issue the command

>git pull

This will update your local copy of the branch with changes that were committed elsewhere.  Your local copy will now be up to date.

-You can delete local branches with:

>git branch -d _localbranchname_



-If you want to contribute to one of the projects.  Please send your Github username to JacksonvilleDev@protonmail.com






 
   


   

















