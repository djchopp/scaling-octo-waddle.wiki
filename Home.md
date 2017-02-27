Jackal Floor Mapper:

A URDF model has been created to be used for the LMS291 attached to the top of the Jackal. It is in the form of a xarco macro file. To use this on the jackal, you will need to generate the URDF using '''rosrun xarco xarco sick_lms291.urdf.xarco > SICK.urdf''' and then place the "SICK.urdf" file in '''/home/rsestudent''' on the Jackel.




Good basic git command reference: [link](http://rogerdudler.github.io/git-guide/ "LINK").

Below are the basic steps to start from scratch:

1. Either create a new repository, or clone one created by a team member. If you have not already done so, create a directory to hold your repos, I created a folder named "EE5900_Repos" in my home directory. I have created the repository in this case so we will use the clone command. Finally change directory into the repo you just cloned.
    * Make the directory ```mkdir ~/EE5900_Repos```
    * Clone the repo ```git clone https://github.com/djchopp/EE5900-Proj1-Group4.git```
    * Go into the repo ```cd EE5900-Proj1-Group4```
2. Next, set up the remote for this specific repo. This you will use this to tell what repository you want to work with. I used the name "p1_origin" but you can use whatever name you want, however it must be unique for each repo you use.
    * Set up the remote ```git remote add p1_origin https://github.com/djchopp/EE5900-Proj1-Group4.git```
3. Make a branch to work in. You will work in this branch until you are finished and then will merge your changes into the master. I used the name "dereks_branch", but you should name it something that identifies it as your branch. Finally push your new branch to the repo using the remote name and branch name you specified.
    * Create a branch ```git checkout -b dereks_branch```
    * Push your branch to the repo ```git push p1_origin dereks_branch```
4. Make a folder to do the tutorials in, I think your user ID is a good name for organization.
    * Make the directory ```mkdir djchopp```
    * Go into your folder ```cd djchopp```
    * Create the readme ```touch README.md```
    * Edit the readme to add neccesary info ```nano README.md```
        * Add name, email address, and a favorite or interesting quote.
        * After you have made your changes hit ctrl-x to exit nano, 'y' to save changes, and enter to accept the name.
5. Add your newly made files to git, commit them (change the message to be something meaningful to this commit), and push them to the repo.
    * Add new files to git ```git add .```
    * Commit the changes ```git commit -m "Added readme for Derek"```
    * Push the changes to the repo ```git push ptest_origin dereks_branch```

Commit and push changes for the tutorials.