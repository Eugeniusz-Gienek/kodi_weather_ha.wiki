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
1. [Installing the plugin](#installing-the-plugin)
2. [Configuring the plugin](#configuring-the-plugin)

## **Installing the plugin**
Installing the plugin step is also quite simple - just use the Kodi repo for installation - this plugin exists there. If you however prefer to have "latest and greatest" (I mean not playing it safe and installing the latest developer version) - then consider the potential issues with stability (though as a developer I try to exclude those as much as possible but you know - if developers write ideal code why QAs exist?), then there is an option to connect to your Kodi server (usually SSH), go to Kodi folder (usually called ".kodi"), there got to plugins folder (usually called "addons"), and there pull from git this plugin like that: `git clone https://github.com/Eugeniusz-Gienek/kodi_weather_ha.git weather.ha` - this will create the "weather.ha" folder (for compatibility with the Kodi repo naming) and there will be the latest development version of the plugin. In this case if you have any issues - you are more than welcome to put it in this repo "Issues" section - just don't report them to Kodi community as they are responsible only for the version from their repo, and even then only partly. Anyways, that's it about installation.

## **Configuring the plugin**
Configuring the plugin step is a bit more involved and consists of two parts - [configuring Home Assistant](#home-assistant-configuration) and [configuring Kodi plugin](#kodi-plugin-configuration). Obviously one cannot configure Kodi Plugin without Home Assistant source data existing so let's start with Home Assistant part.

***

### Home Assistant configuration
The Home Assistant configuration consists of two parts:
  * Setting up the weather forecast
  * Enabling API and getting the token

#### Setting up the weather forecast
(to be continued)
### Enabling API and getting the token
#### Enabling HomeAssistant API
According to [Home Assistant manual](https://www.home-assistant.io/integrations/api/) this section should be added in `configuration.yaml` file:
> `api:`
even without any additional content. From my experience as of time of writing you don't need even this section as I don't have it, for example, and it works just fine.
#### Getting the token
1. Open the Home Assistant web interface in a browser.
2. In the bottom left corner there will be a button with your Home Assistant username and avatar if you had set it. Click that.
3. In the top part of the interface there will be two tabs - "General" and "Security". Navigate to "Security"
4. The bottom section of this tab will be called smth like "Long-lived tokens". At the bottom of it there will be a button "Create token". Click that.
5. It will ask for a token name. Enter smth sensible there. After that you will get a token. Copy it somewhere 'cause as soon as you press "okay" you will just have it in the system and no longer will be able to read it / copy it. If you accidentally missed that - remove the old token, re-create it and this time don't forget to copy it and store somewhere securely. You will need this token once, only when you set up a Kodi plugin. Plugin updates should not override it so basically it's kinda disposable.

***

### Kodi plugin configuration
The Kodi plugin configuration consists of three parts:
  * [Main part](#the-main-part)
  * [Connection](#the-connection-part)
  * [Debug](#the-debug-part)

#### The main part
<u>The **main** part</u> has just two fields there:
* The displayed name - this is basically the name of the your location (e.g. city) in case it won't be taken from Home Assistant, otherwise it will be ignored (if the second field checkbox will be checked)
* If to use the location name from Home Assistant or not - if checked, the previous field will be ignored and the location name will be used which Home Assistant will provide.

#### The connection part
<u>The **connection** part</u> has 5 fields in total:
* URL of the Home Assistant server. This field includes port and protocol. Protocol is either http or https (self-signed certificates are also possible) and port - by default it is 8123 but you might have changed it - if you did this you know it is different, of cource. So the example value will be for this field smth like:
> `http://myhomeassistantserver.local:8123`
* Home Assistant Long Live Token. This is the API key which we can get from Home Assistant - as described in previous section. This is quite a long and messy string so it is not very easy to type it on the TV for example via remote, thus I would highly recommend smartphone application (at least Android one has this functionality) where you may paste the text via app without typing every single character. Unless you want to type every single character. Up to you anyways, I am not telling you what to do.
* ID of the Weather forecast instance. This is the instance of weather forecast from Home Assistant which will provide our data. For example, it may be `weather.home` or smth like that. The instance setup is described in the Home Assistant section.
* ID of the Sun instance. This is basically the Home Assistant instance which provides info on when the sun sets and when it rises. If you didn't change it usually it is called `sun.sun`
* Check SSL certificate - checkbox. If you have
  * https enabled for Home Assistant and either
    * you did not use the Let's Encrypt certificate or other approved by some CA instance certificate - and  you have a self-signed certificate
    * there are some weird issues with the valid (from your point of view for sure) certificate that it is not accepted by Kodi (but actually that's not a Kodi's fault but operation system one, just to be honest)
then you may disable the validation of the SSL certificate by unchecking this checkbox. Obviously security will be way weaker than in the situation when the certificate is checked but that's not always possible, I know. For my custom RootCA this also for some reason has to be unchecked despite OS says it's valid. The custom RootCA thing will be addressed later. Probably. Hopefully.

#### The debug part
<u>The **debug** section</u> is for those who know why they need debugging. It that sound like jebrish for you - please leave the setting there as unchecked. If you know what is that about - well, that's basically the binary switch for allowing or disallowing debugging. Quite obvious.