Welcome to the Kodi Weather Home Assistant wiki!
In this wiki you may find the basics of how to install the plugin and how to connect it to Home Assistant.

# How it works

**The idea** behind the plugin is to use the data which might be already gathered in your Home Assistant and set up there and not rely on multiple weather provider plugins on different instances - e.g. separate for Home Assistant, separate for Kodi. Additionally it doesn't look like there are reliable and working plugins at the moment of writing which can provide the weather to Kodi.

**The working principle** is as follows:
1. There is weather data already gathered in Home Assistant and stored in Home Assistant instances
2. Home Assistant has its own API to provide data which is stored in it via the API key. There are 2 types of keys - short-lasting and long-lasting ones. We are interested in the long-lasting ones for quite obvious reasons.
3. The plugin basically connects via Home Assistant API to - you guessed that - Home Assistant server and requests the data from Home Assistant instance which we have specified in the settings of the plugin. Thus, in order for the plugin to work there should be:
  * Home Assistant Server up and running
  * Home Assistant Server API accessible
  * Valid Home Assistant API key
  * Knowledge of what instance in Home Assistant is the holder of the weather data which we want to share to Kodi
...and those are the crucial things to exist in order for the plugin to work.

# Installation of the plugin

The installation process consists of two simple steps:
1. Installing the plugin
2. Configuring the plugin

**Installing the plugin** step is also quite simple - just use the Kodi repo for installation - this plugin exists there. If you however prefer to have "latest and greatest" (I mean not playing it safe and installing the latest developer version) - then consider the potential issues with stability (though as a developer I try to exclude those as much as possible but you know - if developers write ideal code why QAs exist?), then there is an option to connect to your Kodi server (usually SSH), go to Kodi folder (usually called ".kodi"), there got to plugins folder (usually called "addons"), and there pull from git this plugin like that: `git clone https://github.com/Eugeniusz-Gienek/kodi_weather_ha.git weather.ha` - this will create the "weather.ha" folder (for compatibility with the Kodi repo naming) and there will be the latest development version of the plugin. In this case if you have any issues - you are more than welcome to put it in this repo "Issues" section - just don't report them to Kodi community as they are responsible only for the version from their repo, and even then only partly. Anyways, that's it about installation.

**Configuring the plugin** step is a bit more involved and consists of two parts - configuring Home Assistant and configuring Kodi plugin. Obviously one cannot configure Kodi Plugin without Home Assistant source data existing so let's start with Home Assistant part.
* Home Assistant configuration
(to be written)
* Kodi plugin configuration
(to be written)


(to be continued)