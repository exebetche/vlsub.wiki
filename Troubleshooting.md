Troubleshooting
================================

### If the extension isn't recognized (doesn't appear in "View" menu)


1. Start Vlc in debug mode with file logging :
 * **Windows 32 bits**: Press the touch "Windows" + R and paste this command in the prompt
```dos
%ProgramFiles%\VideoLAN\VLC\vlc.exe --verbose=2 --file-logging --logfile=%HOMEPATH%/vlc_log.txt
```
 * **Windows 64 bits**: Press the touch "Windows" + R and paste this command in the prompt
```dos
%Programfiles(x86)%\VideoLAN\VLC\vlc.exe --verbose=2 --file-logging --logfile=%HOMEPATH%/vlc_log.txt
```
 * **Mac OS X**: Open the folder Applications > Utilities then double click on "Terminal" and paste this:
```bash
/Applications/VLC.app/Contents/MacOS/VLC --verbose=2  --file-logging --logfile=~/vlc_log.txt
```
 * **Linux**: open a terminal (you know how, right?) and paste this:               
```bash
vlc --verbose=2  --file-logging --logfile=~/vlc_log.txt
```
2. Stop Vlc. Now, you should have a file name "vlc_log.txt" in your home directory.
3. Open "vlc_log.txt" and copy all its contents and post it on a pastebin service website (like [pastebin.com](http://pastebin.com/)). You can now remove the file "vlc_log.txt".
4. Post the url of the pastebin on the [home page](https://addons.videolan.org/content/show.php?content=148752) with a short explanation of the problem and mention your operating system and vlc version


### For any other problem (subtitles not downloading, not appearing...) 

1. Start Vlc normally
2. Press Ctrl+M to show the debug console and set "verbosity level" to 2
3. Start your video and Vlsub and follow the steps that produces the problem you noticed
2. Once the problem occured, copy and paste the output on a pastebin service website (like [pastebin.com](http://pastebin.com/))
4. Post the url of the pastebin on the [home page](https://addons.videolan.org/content/show.php?content=148752) with a short explanation of the problem and mention your operating system and vlc version 
