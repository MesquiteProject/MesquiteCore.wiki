# Mesquite Release Protocol

* add new features/bug fixes to changes.html
** check Help>List of new modules
* (major only) examine and possibly resave example files
* check prerelease modules: check code and switch those deemed safe to isPrerelease = false;
** check Help>List of prerelease modules
* set build numbers and version numbers in MesquiteModule.java
* set release dates, version, version numbers, prerelease in Mesquite.java
* search code for Debugg. (should be no instances in release)
* check for prerelease modules using the item in the Help menu
* (major only) run under Windows, Linux, OSX 10.4
