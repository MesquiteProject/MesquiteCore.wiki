# Mesquite Release Protocol

##Lead up to release
###Code
* add new features/bug fixes to History of New Features page (check Help>List of new modules)
* (major only) examine and possibly resave example files
* check prerelease modules (use Help>List of prerelease modules): check code and switch those deemed safe to isPrerelease = false;
* search code for Debugg. (should be no instances in release)
* (major only) test under Windows, Linux, OSX 
* for new modules return current release for getVersionOfFirstRelease; replace constant NEXTRELEASE if that had been used.
* (major only) headless recompile

###Wiki
* update module list in wiki.  You can output a list of all modules installed using items in the Help menu.  Paste into a Textwrangler file; sort and do same for previous version.  Do a file comparison to discover new modules.  If any add them to the module list  in the manual.  (You can also build module list from scratch by searching and replacing & for &amp; then \t for &#8212; then <li> into the list and pasting into the source view of the module list html page.) You may find it useful to output class file names of modules instead (in case names have changed); send command dumpAllModuleClasses to Mesquite


##Immediately before release
###Code
* set build numbers and version numbers in MesquiteModule.java
* set release dates, version, version numbers, prerelease in Mesquite.java

###Release packages
* MacOSX: copy Mesquite_Folder into a new folder (E.g., Mesquite 3.0), and use Disk Utility to create a disk image from that new folder
* Linux: copy Mesquite_Folder, and strip out hidden files using **find . -name ".*" -exec rm -rf {} \;**   Then use GuiTAR or other program to create .tgz file
* Windows: copy Mesquite_Folder, and strip out hidden files using **find . -name ".*" -exec rm -rf {} \;**   Then zip directory

###GitHub
* do all needed pull requests
* do formal release in repository


###Wiki
* update download page links to correct Github release
* update Release Dates page
* update Citing Mesquite page
* update version number on home page
* convert wiki to PDF and upload to mesquiteproject.org

###Server files
* (major only) add new mesquiteFeedbackXXX.py and adjust accordingly, move to server, and set EXECUTABLE bits
* add items to update.xml (or notices.xml) as needed
* change update.xml URL in Installer and Defaults to real ones if needed

