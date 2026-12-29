# GeoFS-All-in-one-Addon
### Please read the README in its entirety to make sure you are installing the script correctly and to stay informed on updates and changes.

#### Updates, school, and where this is going next: 
This addon was originally created for my personal use, and making it public was kind of an afterthought. Since then, it's grown from under ten addons to 26. With the release of GeoFS 4.0 and a growing list of available addons, selecting, integrating, and maintaining them has become increasingly complex. <br/>

Most users probably don't need all 26 addons, but they currently all run simultaneously and eat up system resources and hurt performance. This isn't flexible and defeats the purpose of an "All-in-one" addon. <br/>

In the future, I'd like to move towards a more flexible architecture that allows more customization in each user's addon roster while still providing inter-addon integrations where possible. The goal is to maintain the consolidation, integration, and convenience that makes this addon different from having a list of tampermonkey scripts while allowing it to cater to a wider range of preferences, play styles, and hardware capabilities. <br/>

School has been taking up a lot more of my time than it did when I started this project, and I can't maintain or update it as frequently as I could before. I've received many questions about timelines and updates, especially with the release of 4.0. <br/>

I will definitely be coming back to this project, but as of right now, I don't know when that will be. I'd rather be transparent and not make promises I can't keep. <br/>

In the meantime, here are some cool new addons worth checking out: [GeoFS Living World Addon](https://github.com/MVX-star/GeoFS-Living-World-Addon), [Geofs-EFB-Geofs-first-3d-ipad-](https://github.com/apex-dragon-YT/Geofs-EFB-Geofs-first-3d-ipad-), [Geofs-dashboard](https://github.com/yogeshwar-op/Geofs-dashboard).

Thank you to everyone who has used this project, starred it, forked it, provided feedback, and shown interest in its development. 

#### GeoFS 4.0: 
There is currently no support for GeoFS 4.0, and running this addon may cause it to crash. 

## GeoFS-All-in-one-Addon
Born out of my obsession with having all the addons I could ever need in one place, this addon contains 26 addons, their instructions, and detailed flight procedures, compiled together. <br/>
 -Several of the addons have received some kind of modification/update to ensure full functionality, and to make sure they can run well together <br/>
-If you would like the un-compressed version of one of the scripts, open an issue or ping me on discord (@geofs_pilot_09286) <br/>

![image](https://github.com/user-attachments/assets/e4aa8b4d-49cf-4909-b1b6-401c707fde65)

![image](https://github.com/user-attachments/assets/87f5e24a-64f7-48ae-a5cb-aaa0a3bc5efc)

![image](https://github.com/user-attachments/assets/0ad4a80d-df0e-414d-a7a2-68b45339de31)

## How to use:
Note: depending on the size of your screen, everything might not fit on the UI bar. If this happens, simply zoom out the site (ctrl-). Some of the scripts included need Tampermonkey, so I recommend using that method, but if you really don't want to, you can inject the script into the console. 
### Console
#### Bookmarklet
-Bookmark any page, left click on it, press Edit, and replace the URL with the contents of bookmarklet.js <br/>
-Run the script **BEFORE** GeoFS loads. You will have to do this every time you open GeoFS. <br/>
-No need to update, automatically runs latest version <br/>
#### Pasting into console
-Press F12/Ctrl+shift+I/Ctrl+shift+J and go to the Console tab. <br/>
-Paste in the contents of main.js at the > symbol **BEFORE** GeoFS loads and hit Enter <br/>
-You will have to do this every time you go to GeoFS. <br/>
### Tampermonkey - recommended
-Install [Tampermonkey](https://www.tampermonkey.net/) <br/>
-Click [here](https://github.com/geofs-pilot/GeoFS-All-in-one-Addon/raw/main/GeoFS-All-in-one-Addon.user.js) to install the script <br/>
-No need to update, automatically runs latest version <br/>
#### IMPORTANT NOTES: 
1. For Tampermonkey to work, you will have to enable developer mode on the "Manage extensions" page. Also, enable User Scripts in the tampermonkey extension settings. For more info, take a look at Tampermonkey's [FAQ](https://www.tampermonkey.net/faq.php?version=5.3.3). <br/>
2. You will be prompted to log in to Puter the first time you use AI ATC. Just click 'Create New Account' and create an account. <br/>
3. You may also have to relaunch the window if Tampermonkey doesn't work immediately. <br/>
## Addons included:
Option menu with flight procedures <br/>
GeoFS-AI-ATC <br/>
GeoFS-Ad-Remover <br/>
Autoland++ <br/>
geofs-autothrottle <br/>
Better-GeoFS-NAV-Map <br/>
GeoFS-Camera-cycling <br/>
geofs-cockpit-volume <br/>
geofs-charts <br/>
GeoFS-Chat-Fix <br/>
GeoFS-Extra-Vehicles <br/>
GeoFS-Failures <br/>
GeoFS-Flight-Path-Vector <br/>
GeoFS-Fuel <br/>
GeoFS-GPWS-Callouts <br/>
GeoFS-Information-Display <br/>
Geofs-Jetbridge <br/>
GeoFS-Landing-Stats <br/>
geofs-overpowered-engines <br/>
GeoFS-Pushback <br/>
randomJobs <br/>
Realism-pack. <br/>
GeoFS-Sky-Dolly <br/>
GeoFS-Slew-Mode <br/>
GeoFS-Taxiway-Lights <br/>
GeoFS-Taxiway-Signs <br/>
uiTweaks <br/>
## Other things to check out
-[Extra Maritime Structures](https://github.com/TotallyRealElonMusk/GeoFS-Extra-Maritime-Structures/blob/main/main.js) <br/>
-[FMC route collection](http://sites.google.com/view/gpg-2-0/home?authuser=0) <br/>
-https://skyvector.com/<br/>
-https://www.aviationhunt.com/ <br/>
-[Simbrief](https://dispatch.simbrief.com/home) <br/>
-https://opennav.com/ <br/>
-https://www.openaip.net/ <br/>
-https://www.helisimmer.com/how-to-fly-helicopters
## Credits
Some procedures were written with the help of ChatGPT. <br/>
https://sites.google.com/view/geofs-flights-channel/flight-procedures <br/>
https://github.com/avramovic/GeoFS-AI-ATC/tree/master <br/>
https://github.com/RadioactivePotato/GeoFS-Ad-Remover/tree/main <br/>
https://github.com/jtpotato/geofs-scripts/tree/main/Autoland%2B%2B <br/>
https://github.com/meatbroc/geofs-autothrottle/tree/main <br/>
https://github.com/RadioactivePotato/Better-GeoFS-NAV-Map/tree/main <br/>
https://github.com/geofs-pilot/GeoFS-Camera-cycling/tree/main <br/>
https://github.com/mansoorbarri/geofs-charts/tree/main <br/>
https://github.com/ZetaPossibly/GeoFS-Chat-Fix/tree/main <br/>
https://github.com/geofs-pilot/geofs-cockpit-volume/tree/main <br/>
https://github.com/af267/GeoFS-Extra-Vehicles/tree/main <br/>
https://github.com/tylerbmusic/GeoFS-Failures <br/>
https://github.com/tylerbmusic/GeoFS-Flight-Path-Vector <br/>
https://github.com/geofs-pilot/GeoFS-Fuel <br/>
https://github.com/tylerbmusic/GeoFS-GPWS-Callouts <br/>
https://github.com/RadioactivePotato/GeoFS-Information-Display <br/>
https://github.com/Spice9/Geofs-Jetbridge/tree/main <br/>
https://github.com/scitor/GeoFS/tree/master/randomJobs <br/>
https://github.com/tylerbmusic/GeoFS-Landing-Stats <br/>
https://github.com/geofs-pilot/geofs-overpowered-engines/tree/main <br/>
https://github.com/TotallyRealElonMusk/GeoFS-Pushback <br/>
https://github.com/NVB9ALT/Realism-pack./tree/main <br/>
https://github.com/tylerbmusic/GeoFS-Sky-Dolly <br/>
https://github.com/tylerbmusic/GeoFS-Slew-Mode <br/>
https://github.com/tylerbmusic/GeoFS-Taxiway-Lights <br/>
https://github.com/tylerbmusic/GeoFS-Taxiway-Signs/tree/main <br/>
https://github.com/scitor/GeoFS/tree/master/uiTweaks <br/>
