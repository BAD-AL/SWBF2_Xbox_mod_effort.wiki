
## XLAST
The XLAST program is pretty easy to use. We use the 'Build for DVD' feature. Look at the following for an example of what your XLAST file should look like:

https://github.com/BAD-AL/SWBF2_Xbox_mod_effort/blob/master/MapPorts/ChristmasInJingleTown/JingleTown.xlast

### TitleID
Make sure it is "4c41001a" (for SWBFII)
### PubOfferingID
In that file we have ```PubOfferingID="0000025"``` this refers to the 'TDATA' location that the addon will be stored at. Shaymin posted a 'sign up sheet' [here](https://docs.google.com/spreadsheets/d/1qXj4D0gbCKj9WXsyYxU_07psH_JUFoxW0NoVDV3BwV4/edit#gid=0) to make sure we don't step over one another when creating SWBFII DLC installers. 
### Icons
When first building I was getting errors with XLAST regarding missing icons. I suggest placing 2 bmp images in the same folder as your XLAST file and naming them  "Dash_icon_64x64.bmp" and "Dash_icon_168x128.bmp" (making them the correct dimensions) as I have in the referenced XLAST file.
### Manifest
As the Readme in the modtools also says, make sure you keep this file up to date with all the stuff you are putting in your addon package.
### XLAST output
The XLAST output gets put into a folder called 'Offline', we'll copy these files to our custom installer.

### Installer
The installers we use were initially created by "Harcroft and Amygrrl" to install the Pandemic created DLC that onto modded OG XBOXes.
To create your addon installer, start by downloading an existing one from [here](https://www.moddb.com/mods/star-wars-battlefront-2-xbox-mod-map-dlc-installers). You can customize this to suit your needs. For Christmas in Jinglin' town I edited/replaced/added the following:
1. ambient/ambient.wma (ambient music that plays when the installer program is running)
2. CDXMedia/CDX.inx (defines the buttons, informs of install paths, preview image)
3. Readme.txt
4. Uninstall.txt
5. content/$c/4c41001a<PubOfferingID>/<all_my_mod_files> (the content of the 'Offline' folder)

Now you have a package you can use on your XBOX, FTP the files over to your OG XOBX and run the installer.
* [Here's a video of installing on a modded XBOX360 from a USB drive](https://youtu.be/0pmNihL0fT0)