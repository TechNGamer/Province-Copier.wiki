# Changelog for Province Copier
* 2.1.1 (Pre Release state):
  * Created a new tab program called Comparer.
  * Reworked progress bar handling.
  * Moved to a 3 number versioning system instead of Visual Studio's 4 numbers.
* 2.0.1.1:
  * Overhauled the program.
  * Organized .java files.
  * Made program more OOP friendly.
  * Fixed Transfer.java so now it runs first go.
  * Only argument is -debug
  * Preferences do not save, read console on launch.
* 1.0.3.2:
  * Reverted back to original range functionality.
  * Now all you have to do is point the program to the EU4 home folder.
    * Please edit savespaces to fit this.
  * Known bug: Settings does not save and has been temp disabled in public version until it has been fixed.
* 1.0.3.1 - The Multi-Thread Update:
  * Removed the 2 new args from 1.0.2.8
  * Now UI is scalable without the use of command prompt/terminal/powershell
  * Rewrote LogWriter.class
  * Added a progress bar and notifications when done.
  * The UI no longer freezes when the copy operation happens.
  * Now with Linux Support!
* 1.0.2.8:
  * Removed "debug" from argument list.
  * Rewrote the Transfer class and is slightly more efficient.
    * Added 2 new classes:
      * NumericFileSort.class
      * LogWriter.class
  * Added a log writing class to replace debug.
  * Removed useless UI elements.
  * Added a new SaveSpace format so you can use it on multiple platforms
  * Added 2 new args:
    * /width or /w
      * ex: /w 1920
      * Will not go below 550
    * /height or /h
      * ex: /h 1080
      * Will not go below 425
  * Changed how the range worked. Now works as this: [n1, n2)
* 1.0.2.5:
  * Overhauled efficiency.
  * Added rang modifier. Example: 1-100.
* 1.0.2.2:
  * Improved efficiency of search.
  * Fixed repeated checks.
* 1.0.2.0:
  * Added save function, need to use .savespace in order to save with folder name.
  * Added load function.
  * Added new argument, see Command Lines.txt.
  * Improved word wrapping.
  * Now the program will copy even if extra spaces are inputted.
* 1.0.1.3:
  * General Improvements