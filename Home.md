**Instructions for the use of mesaepics repository**
 
1. Open Git CMD or Git Bash.
2. Change the current working directory to the location where you want the cloned directory to be made.
3. Clone the mesaepics repository into your local directory
   > git clone git@github.com:JGU-MESA/mesaepics
   # pill file largers than 100MB from the git large file storage
   > git lfs pull 
4. Create your own branch
   > git branch YOUR BRANCH
5. Switch to your own branch 
   > git checkout YOUR BRANCH
6. Creat a folder for your EPICS Device Support, naming after the device. 
7. Creat subfolders device_config, ioc_config and SAVERST_config under the folder.
8. Copy the DEVICE.db DEVICE.proto DEVICE.subs files to the device_config folder 
   Copy the startioc.DEVICE to the ioc_config folder 
   Copy the AutoSaveSetup_DEVICE.cmd and info_DEVICE.sav to the SAVERST_config folder.

   


If you have a file larger than 100MB, please use git large file storage. 
https://help.github.com/articles/moving-a-file-in-your-repository-to-git-large-file-storage/






Edit your program

>git push remote YOUR BRANCH


Preference add git repository https://github.com/JGU-MESA/mesacss.git

File>Import>Git>Projects from Git>Clone URL >Branch selection>setting Directory (e.g. C:\Users\Bai\CSS-Workspaces\Default)>import as general project>

right click>share project>


Modules/A/version1

creat a folder "device name"> create a folder with version "V 1.0",
/device configuration .db .proto .subs
/ioc configuration st.cmd
/SAVE&RST configuration init_positions.sav autosave ...


put .db .proto .subs st.cmd 
https://de.wikipedia.org/wiki/Versionsnummer
test version V0.* released version V1.*