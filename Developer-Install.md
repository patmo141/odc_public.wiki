##Instalation for Development of Frequent Updating##

1.Install [Blender](https://www.blender.org/download/)

2.Set up a "scripts" folder somewhere on your computer.  It should contain two sub-folders: "addons" and "modules"
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/scripts_folder.png)

3.Tell Blender where that scripts folder is.
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/scripts_folder_2.png)

4.Install [GIT](https://git-scm.com/downloads). I prefer a simple [GUI (graphical user interface)](https://git-scm.com/downloads/guis) like GitExtensions.
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/GITExtesions.png)

5.Clone the project into the **addons **folder you set up in step 2.

  Using the GUI:
  ![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/git_clone_1.png)

  Or Using Command Line:

    cd C:/scripts/addons
    git clone https://github.com/patmo141/odc_public odc_public
    

  ![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/git_clone_2.png)

6.  Enable the addon in user preferences.

7.  Now, setup your project for editing in the directory that you cloned.  You can then push/pull changes as needed from github and when restarting blender, it will automatically reload the addon!
