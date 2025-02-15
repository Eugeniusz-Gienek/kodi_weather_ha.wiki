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

(to be continued)