Welcome to the iTunes-Android-Sync wiki!
# System Requirements
Operating System: Windows (Tested and working on Windows 10)
  

## What can this do?
### Forward Sync
This program can copy files from your computer to your Android device. It will also detect which files should not be on your Android device and remove them. 
### iTunes Playlist Sync
This program can parse your iTunes Library.xml files to produce all of your iTunes Playlists. Smart playlists can also be created from this Library.xml file. There are some unnecessary iTunes playlists that are created automatically which are automatically removed. The criteria for this removal is an empty playlist.
## What can't this do?
### Forward Sync
Can't choose which files to sync. Current file types that are able to be sync'ed are the audio file formats listed on [this wikipedia page.](https://en.wikipedia.org/wiki/Audio_file_format#List_of_formats)
### Backward Sync
`This is a work in progress and will be implemented later.`
  

# How to Use
## Android Debug Bridge (ADB)
First you will need to get [ADB](http://forum.xda-developers.com/showthread.php?p=48915118#post48915118) by clicking the link and following the instructions. You want to install **ADB** and the **drivers** using this tool.
## Enable Android Debugging
Next you will need to enable debugging on your Android device. This can be done by going into `Settings` then `Developer options`. If you do not have the `Developer options` setting in your `Settings menu` then go to `About phone` and tap `Build number` until it unlocks the `Developer options` setting.