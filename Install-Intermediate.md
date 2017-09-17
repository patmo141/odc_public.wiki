##Installation for Easy Frequent Updating or Developing##

This may seem like a lot for the regular user, but if you want an easy way to quickly update the addon, setting it up this way will save you a lot of time.  It makes installing the latest version of the addon as simple as a button click and restarting blender.  Furthermore, if you don't like the update, it makes reverting back to previous versions of the addon just as easy!  Here is how you do it.

1.Install [Blender](https://www.blender.org/download/)

2.Set up a "scripts" folder somewhere on your computer.  It should contain two sub-folders: "addons" and "modules"
[[images/developer_install/scripts_folder.png]]

3.Tell Blender where that scripts folder is.
[[images/developer_install/scripts_folder_2.png]]

4.Install [GIT](https://git-scm.com/downloads). I prefer a simple [GUI (graphical user interface)](https://git-scm.com/downloads/guis) like GitExtensions.
[[images/developer_install/GITExtesions.png]]

5.Clone the project into the **addons** folder you set up in step 2.

  Using the GUI:
  [[images/developer_install/git_clone_1.png]]

  Or Using Command Line:

    cd C:/scripts/addons
    git clone https://github.com/patmo141/odc_public odc_public
    

  [[images/developer_install/git_clone_2.png]]

6.  Enable the addon and it's dependencies in user preferences.
[[images/easy_install/mesh_relax.png]]
[[images/easy_install/loop_tools.png]]
[[images/easy_install/enable_addon.png]]

7.  Whenever you want to update the addon, simply run "git pull" from the command line, or using your Git GUI.
[[images/developer_install/git_pull.png]]

8.  To revert back to a particular version.  Simply "checkout" that version with GIT and then restart Blender.
[[images/developer_install/git_checkout.png]]

