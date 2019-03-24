# Creating a Release Version

Release versions of the script are available from this repository.

When various scripts are updated or modified, the final step is to create a release version from the components.

The scripts can  
To make a release version of the StyleCleanup script, you need a Mac with the Apple Developer tools (https://developer.apple.com/xcode/) installed, and the command line tools too.

## Modules

The StyleCleanup.jsx script in the repository is built from a number of distinct modules.

A module is a collection of JavaScript source code which provides a feature set.

Modules are used to help code re-use and to help structure the code for readability. 

The shared modules used by the StyleCleanup script will also be used by other scripts; it allows us to write a feature set once, and then use it in multiple scripts.

The shared modules are stored in a subfolder called 'SharedCode'. 

At the time of this writing, two shared modules are available: LOG and UTILS.


