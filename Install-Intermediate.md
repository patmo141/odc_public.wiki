##Installation for Easy Frequent Updating or Developing##

This may seem like a lot for the regular user, but if you want an easy way to quickly update the addon, setting it up this way will save you a lot of time.  It makes installing the latest version of the addon as simple as a button click and restarting blender.  Furthermore, if you don't like the update, it makes reverting back to previous versions of the addon just as easy!  Here is how you do it.

1.Install [Blender](https://www.blender.org/download/)

2.Set up a "scripts" folder somewhere on your computer.  It should contain two sub-folders: "addons" and "modules"
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/scripts_folder.png)

3.Tell Blender where that scripts folder is.
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/scripts_folder_2.png)

4.Install [GIT](https://git-scm.com/downloads). I prefer a simple [GUI (graphical user interface)](https://git-scm.com/downloads/guis) like GitExtensions.
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/GITExtesions.png)

5.Clone the project into the **addons** folder you set up in step 2.

  Using the GUI:
  ![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/git_clone_1.png)

  Or Using Command Line:

    cd C:/scripts/addons
    git clone https://github.com/patmo141/odc_public odc_public
    

  ![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/git_clone_2.png)

6.  Enable the addon and it's dependencies in user preferences.
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/mes_relax.png)
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/loop_tools.png)
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/enable%20addon.png)

7.  Whenever you want to update the addon, simply run "git pull" from the command line, or using your Git GUI.
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/git_pull.png)

8.  To revert back to a particular version.  Simply "checkout" that version with GIT and then restart Blender.
![](https://dl.dropboxusercontent.com/u/2586482/odc_public_documentation/git_checkout.png)

