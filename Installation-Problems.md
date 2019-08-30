# Fixing installation problems 

There are few suggestions which I keep sending to users first, when any installation problems occur. They are now listed here, please, try them and only of they don't work, let me know and work with me on figuring out why you cannot install the packages.

But first: 
Make sure you have the latest Installer version (currently v1.07) : [GHInstaller_IrenaNika_v1.0X.pxp](https://usaxs.xray.aps.anl.gov/software/irena) 
Did you read them Inst_Help notebook when you opened the Installer.pxp file in Igor? 
If you freshly installed Igor Pro, did you quit and start again? This will create needed folders. 

## Installation failed first time
Most commonly zip file SAXS_IgorCode-MonthYear.zip is corrupted or files are corrupted during unzipping. This is common on Windows when network safety tools or antivirus software prevents my code from working right. Easy first solution: **Delete the zip file SAXS_IgorCode-MonthYear.zip and folder SAXS_IgorCode-MonthYear from your desktop and run again.** Sometimes it helps to run this second time while connected to different network connection (like home without overzealous facility IT).

## Installation failed second time
OK, so second attempt to get proper files on desktop failed. We need to do it for the code - something is preventing IgorPro form properly talking to Github. Firewall on your computer or something on network. Open the [Github release page](https://github.com/jilavsky/SAXS_IgorCode/releases) in the web browser. **Download for the release (or prerelease = beta) from assets _zip file_ with source code. Copy from within this zip file the folder of the same name as the file is on the desktop.**
Install now using "Use Local Folder?" : **check the "Use Local Folder?" checkbox, select in the dialog which opens the folder you just unzipped in step above, and push "Select folder". Check right checkboxes on what you want installed and Install what you need. **

## Installation failed third time?
Well, this is interesting. My next suggestion is to wipe Igor Pro and reinstall the latest version. After this suggestion, no one came with more issues recently, so if it still keeps failing, let me know. 

Important: Do NOT overthink this. This should work (and 99% of times it does) at push button/check few checkboxes/push button. Works fine for newbies, Igor gurus seem to find ways to prevent this from working. So let it do its job... 

  