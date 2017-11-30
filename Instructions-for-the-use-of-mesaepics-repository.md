**Instructions for the use of mesaepics repository**
 
1. Open Git CMD or Git Bash and change the current working directory to the location where you want the cloned directory to be made.
2. Clone the mesaepics repository into your local directory
   > git clone https://github.com/JGU-MESA/mesaepics.git

3. Create your own branch and switch to your branch
   > git branch YOUR BRANCH

   when you have already created YOUR BRANCH, please fetch your branch locally
   > git fetch origin YOUR BRANCH

   > git checkout YOUR BRANCH

   Update a local branch with the changes from a tracked remote branch
   > git pull origin YOUR BRANCH

   
Or
    clone a specific Git branch (if you have done step 1 to 3, please ignore this step)
   > git clone -b YOUR BRANCH https://github.com/JGU-MESA/mesaepics.git

   If you want to work on files larger than 100MB, please pull file larger than 100MB from the git large file storage
   > git lfs pull 
 
4. * 4.1 Create a folder for your EPICS Device Support, naming after the device. 
   * 4.2 Create the version subfolder under the folder. e.g. V1.0. 
       How to define version number, please see [Software versioning](https://de.wikipedia.org/wiki/Versionsnummer)
   * 4.3 Create subfolders device_config, ioc_config and SAVERST_config under the version folder.
5. * 5.1 Copy the DEVICE.db DEVICE.proto DEVICE.subs files to the device_config folder. 
   * 5.2 Copy the startioc.DEVICE to the ioc_config folder. 
   * 5.3 Copy the AutoSaveSetup_DEVICE.cmd and info_DEVICE.sav to the SAVERST_config folder.
   * 5.4 Copy README in the Version folder.
6. Add file contents to the index and record changes to the repository.
   > git add mesaepics/DEVICE/

   > git commit -m "message"   
7. Push commits made on your local branch to the mesaepics repository.
   > git push origin YOUR BRANCH

   If you have a file larger than 100MB, please use [git large file storage](https://help.github.com/articles/moving-a-file-in-your-repository-to-git-large-file-storage/)
   
## Only when you finish a released version, you are allowed to merge to the master branch. If you have a merge conflict, please make use of [git merge strategy](https://github.com/JGU-MESA/mesaepics/wiki/Git-merge-strategy). 




