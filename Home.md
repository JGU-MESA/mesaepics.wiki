**Instructions for the use of mesaepics repository**
 
1. Open Git CMD or Git Bash and change the current working directory to the location where you want the cloned directory to be made.
2. Clone the mesaepics repository into your local directory
   > git clone git@github.com:JGU-MESA/mesaepics
   > > pull file largers than 100MB from the git large file storage
   > > > git lfs pull 
3. Create your own branch and switch to your branch
   > git branch YOUR BRANCH
   > > git checkout YOUR BRANCH
4. * 4.1 Creat a folder for your EPICS Device Support, naming after the device. 
   * 4.2 Creat the version subfolder under the folder. e.g. V1.0. 
       How to define version number, please see [Software versioning](https://de.wikipedia.org/wiki/Versionsnummer)
   * 4.3 Creat subfolders device_config, ioc_config and SAVERST_config under the version folder.

       > mesaepics> 
> > DEVICE> > > Version> > > > device_config/DEVICE.db DEVICE.subs DEVICE.proto
                               > > > > ioc_config/startioc.DEVICE
                               > > > > SAVERST_config/AutoSaveSetup.DEVICE, init_DEVICE.sav
                               > > > > README
5. * 5.1 Copy the DEVICE.db DEVICE.proto DEVICE.subs files to the device_config folder. 
   * 5.2 Copy the startioc.DEVICE to the ioc_config folder. 
   * 5.3 Copy the AutoSaveSetup_DEVICE.cmd and info_DEVICE.sav to the SAVERST_config folder.
   * 5.4 Copy README in the Version folder.
6. Add file contents to the index and record changes to the repository.
   > git add mesaepics/DEVICE/
   > > git commit -m "message"   
7. Push commits made on your local branch to the mesaepics repository.
   > git push origin YOUR BRANCH
   * If you have a file larger than 100MB, please use  
[git large file storage](https://help.github.com/articles/moving-a-file-in-your-repository-to-git-large-file-storage/)








Preference add git repository https://github.com/JGU-MESA/mesacss.git

File>Import>Git>Projects from Git>Clone URL >Branch selection>setting Directory (e.g. C:\Users\Bai\CSS-Workspaces\Default)>import as general project>

right click>share project>


Modules/A/version1

creat a folder "device name"> create a folder with version "V 1.0",
/device configuration .db .proto .subs
/ioc configuration st.cmd
/SAVE&RST configuration init_positions.sav autosave ...

