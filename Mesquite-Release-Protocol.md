# Mesquite Release Protocol

## Lead up to release
### Code
* look at log of reported errors for common crashes/etc.
* bring up to date new features/bug fixes in manual
* test and possibly resave example files
* check prerelease modules (use Help>List of prerelease modules): check code and switch those deemed safe to isPrerelease = false;
* search code for Debugg. (should be no instances in release)
* (major only) test under Windows, Linux, OSX 
* for new modules return current release for getVersionOfFirstRelease; replace constant NEXTRELEASE if that had been used.
* (major only, every decade or so) headless recompile

## Release process
### Documentation (manual)
* update Release Dates page
* update How To Cite Mesquite page
* update version number on home pages (index.html and home.html)
* update History of New Features page
* make sure changes are pushed to development branch on GitHub

### Code & Workspace
* search for RELEASEPROTOCOL in source for places that need checking/setting. Most are mentioned below:
* set build numbers and version numbers in MesquiteModule.java
* set release dates, version, version numbers, prerelease in Mesquite.java
* set release year in copyright string in AboutPanel and logInitString of Mesquite.java (search for previous year released)
* change update.xml URL in Installer and Defaults to real ones if needed
* edit as needed update.xml, install.xml, and notices.xml files. These will be in the docs folder in MesquiteCore.
* push changes to Github
* save copy of the Eclipse workspace (important to help test behaviour of whole builds/workspaces)
* store server logs and zero them on server to start fresh

### Preparing Zephyr/Chromaseq/Cartographer packages for release
* Follow protocols on [Mesquite Package Release Protocol](https://github.com/MesquiteProject/MesquiteCore/wiki/Mesquite-Package-Release-Protocol) page
* Move the package folder into to-be-released Mesquite_Folder/mesquite/
* Once each package is ready, make sure latest docs folder is in the corresponding package folder (e.g., zephyr/docs from Workspace moved into to-be-released Mesquite_Folder/mesquite/zephyr/)

### Make release bundles for macOS, Windows, Linux
* Make sure jars and apps folders are complete
* Move latest docs folder into Mesquite_Folder. Delete noticesAndUpdates therein.
* Use the OS-specific base Mesquite_Folders by copying the universal base three times, for OS X, Linux and Windows (at least mesquite/ and docs/, perhaps also images, jars, examples).
* Make the downloaded bundles for each OS:
	* MacOSX: Use Disk Utility to create a disk image from the folder (e.g. Mesquite 3) that contains Mesquite_Folder. HOWEVER you also need to sign and notarize the dmgs.
	* Linux: create the tgz file from macOS so as to avoid .DS_Store and other litter:  **COPYFILE_DISABLE=1 tar  --exclude='.DS_Store' -cvzf mesquite.tgz Mesquite_Folder**
	* Windows: cd into Mesquite_Folder, and strip out hidden files using **find . -name ".*" -exec rm -rf {} \\;**   Then zip directory using NOT the standard MacOS X Compress File feature, but instead something like YemuZip that removes the extraneous files etc. made by the Mac.

### GitHub
* do all needed pull requests.  To merge development branch into the master branch in Github, do a pull request with base: master and compare: development.  Do this after everything, including notices.xml, is updated.
* do formal release in repository.  Upload dmg, zip, tgz files.
* Copy update.xml, install.xml, and notices.xml files to UBC server and to old Github location for older versions to find.

### Publicity
* Users get notified via notices.xml
* Post on Bluesky that there's a new version
* Post on MesquiteProject Facebook page
* Post on MesquiteProject Google Group

### Server files
* Redirects on mesquiteproject.org are:
	* mesquite/index.html to http://www.mesquiteproject.org
	* mesquite/mesquite.html to http://www.mesquiteproject.org
	* mesquite/Mesquite_Folder/docs/mesquite/manual.html to http://www.mesquiteproject.org
	* mesquite/download/index.html to http://www.mesquiteproject.org/Installation.html