The DropScripts are a collection of useful scripts which are available below the 'DropScripts' folder.

Each of these scripts is a command-line script which can perform a certain task on a certain file.

They are meant to be bundled with the DropToScript app, so they can be used in a Drag&amp;Drop fashion.

In order to collect all available DropScripts and bundle them into the DropToScripts.a.a.a-s.s.s.zip archive in the ReleaseVersions folder, you need to double-click
```
makerelease.command
```
on a Mac.

This Mac command line script will 
- unzip the DropToScripts.a.a.a-s.s.s.zip
- remove any old versions of the DropScripts
- update the common area for all PHP DropScripts below the DropScripts folder to match the common area of the DropScriptTemplate.php file
- collate and copy all DropScripts from below the DropScripts folder into the Mac, Windows and Linux version of the app
- change the line endings for the Windows versions to CRLF (instead of LF)
- re-zip the archive

