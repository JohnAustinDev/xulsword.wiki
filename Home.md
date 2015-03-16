# Compilation instructions for MS-Windows

## Build requirements
The following programs need to be in your command path:
  * [7-zip](http://www.7-zip.org/download.html) (command line version)
  * [Perl](http://www.activestate.com/activeperl/downloads/)
  * [MSVC8 C++ Compiler](http://www.softpedia.com/get/Programming/Other-Programming-Files/Microsoft-Visual-C-Toolkit.shtml) (the Express Edition works great)
  * [MS-Windows SDK](http://www.microsoft.com/downloads/details.aspx?familyid=0baf2b35-c656-4969-ace8-e4c0c0716adb&displaylang=en). Old SDK versions like [Windows Server 2003 SP1 Platform SDK](http://www.microsoft.com/en-us/download/details.aspx?id=6510) work just fine. For quickest install, use the web-install and choose what parts you want to download. All that is required to build xulsword is the `Include` and `Lib` subdirectories.

-----

## Compilation Steps
  * Get the xulsword code from GitHub.
  * Get [the XulRunner runtime](https://developer.mozilla.org/en/XULRunner).
  * Get [Clucene](http://sourceforge.net/projects/clucene/files/clucene-core-stable/0.9.21b/).
  * Get [SWORD](http://crosswire.org/svn/sword) source code.
  * Update the paths and settings in the `/build/build_settings.txt` file.
  * Run `/build/build.pl`
  * Start the program by running `/build/run-xulsword-dev.pl` (which is created when you build xulsword). The development version of the program has a hidden button which displays useful debugging features when clicked. This invisible button is located JUST under the top menu bar at the FAR right of the xulsword window. Debugging buttons will appear in that same area when the invisible button is clicked.

-----

## Build Controls
Build controls are in `/build/build_settings.txt`. Build the Development version, Portable version, Firefox extension, and Setup installer version by setting their values to "true". Install modules with your build by adding your repository path(s) and by adding SWORD module names to the `IncludeModules` line. Various user preferences can be set in `/build/build_prefs.txt` as well.

-----

## Security Module
To help protect texts from tampering, a security module is provided. To use the security module, set `UseSecurityModule` to true and set the path of `KeyGenPath` to your key generator. 

----

## Locale Creation
See Locale_Creation
