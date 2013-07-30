Troubleshooting
================================

### If the extension isn't recognized (doesn't appear in "View" menu)


1. Start Vlc in debug mode from the terminal/cmd.exe:
 * On Windows 32 bits: `start /D "%ProgramFiles%\VideoLAN\VLC\" vlc.exe --verbose=2`
 * On Windows 64 bits: `start /D "%Programfiles(x86)%\VideoLAN\VLC\" vlc.exe --verbose=2`
 * On Mac : `/Applications/VLC.app/Contents/MacOS/VLC --verbose=2`
 * On Linux : `vlc --verbose=2`
2. Copy and paste the output on a pastebin service website (like [pastebin.com](http://pastebin.com/))
3. Post the url of the pastebin on the [home page](https://addons.videolan.org/content/show.php?content=148752) with a short explanation of the problem and mention your operating system and vlc version 

### For any other problem (subtitles not downloading, not appearing...) 

1. Start Vlc normally
2. Press Ctrl+M to show the debug console and set "verbosity level" to 2
3. Start your video and Vlsub and follow the steps that produces the problem you noticed
2. Once the problem occured, copy and paste the output on a pastebin service website (like [pastebin.com](http://pastebin.com/))
4. Post the url of the pastebin on the [home page](https://addons.videolan.org/content/show.php?content=148752) with a short explanation of the problem and mention your operating system and vlc version 
