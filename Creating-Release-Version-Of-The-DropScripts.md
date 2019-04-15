The DropScripts are a collection of useful scripts which are available below the 'DropScripts' folder.

Each of these scripts is a command-line script which can perform a certain task on a certain file.

They are meant to be bundled with the DropToScript app, so they can be used in a Drag&amp;Drop fashion.

In order to collect all available DropScripts and bundle them into the DropToScripts.n.n.n.zip archive in the ReleaseVersions folder, you need to double-click
```
makerelease.command
```
on a Mac.

This Mac command line script will 
- unzip the DropToScripts.n.n.n.zip
- remove any old versions of the DropScripts
- collate and copy all DropScripts from below the DropScripts folder into the Mac, Windows and Linux version of the app
- re-zip the archive

