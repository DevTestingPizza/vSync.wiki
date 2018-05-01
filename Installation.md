# Installation

1. Download the latest release by going to the `<> Code` tab at the top of this repository page, then click `🔖 releases` and download the latest version.
2. Extract the zip file and open up the "vSync-<version>" folder.
3. You should now see a "vSync" folder and some other files. Ignore the other files, and copy the "vSync" folder into your `/resources/` folder of your server.
4. Add `start vSync` somewhere in your `server.cfg` file and restart your server.

# Troubleshooting
If you get a message when trying to join the server, that looks like this: "Could not load resource vSync", then make sure you installed vSync the following way: `/resources/vSync/`. If it looks like this: `/resources/vSync/vSync` or something similar, then you've made a mistake, make sure all files are located in the 1st "vSync" folder in that case, clear your server cache _once_ and restart the server.
