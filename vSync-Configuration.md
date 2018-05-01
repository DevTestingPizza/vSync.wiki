# Configuration

If you've installed vSync successfully, open up the `sv_server.lua` file inside your `/resources/vSync/` folder.
Next, edit the `admins` table at the top of the file, simply add a new line below the existing identifiers in there, and add all player identifiers that you want to give access to the `/weather` and `/time` commands, each being on a new line. Just like the example shows.

If you want to disable dynamic weather changes by default, then set `DynamicWeather = true` to `DynamicWeather = false`.

This is all you need to change, there is no need to change anything else in this file, or in the other files. Simply restart the server to update the settings.

