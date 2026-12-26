Welcome to the Kodi Weather Home Assistant wiki!
In this wiki you may find the basics of how to install the plugin and how to connect it to Home Assistant.

> This page describes version 0.0.7.0 and newer. Older versions don't have the setup button - for those see [the manual way](#the-manual-way-expert-level) below, it still works the same.

# How it works

**The idea** behind the plugin is to use the data which might be already gathered in your Home Assistant and set up there and not rely on multiple weather provider plugins on different instances - e.g. separate for Home Assistant, separate for Kodi. Additionally it doesn't look like there are reliable and working plugins at the moment of writing which can provide the weather to Kodi.

**The working principle** is as follows:
1. There is weather data already gathered in Home Assistant by some weather integration
2. Home Assistant has its own API to provide that data, and the API needs a key (token). There are short-lasting and long-lasting ones - the plugin uses a long-lasting one, for quite obvious reasons.
3. The plugin connects via that API to - you guessed that - your Home Assistant server and asks it for the weather of the weather entity chosen in the settings.

Since version 0.0.7.0 you don't have to collect all of this by hand anymore. The plugin finds Home Assistant on your network by itself, you log in with your phone by scanning a QR code (the plugin then creates the long-lasting token itself) and it picks the weather entity. And after that a small background service keeps an eye on it - if your Home Assistant gets a new IP address from the router, for example, the weather just keeps working.

# What you need
* Home Assistant up and running, reachable from Kodi
* Some weather integration set up in Home Assistant (see [below](#setting-up-the-weather-in-home-assistant) if you don't have one yet)
* Kodi 19 or newer
* For the easiest login: a phone with a camera, connected to the same home network as Kodi (Wi-Fi, not mobile data)

# Installing the plugin
Installing the plugin step is quite simple - just use the Kodi repo for installation - this plugin exists there.

If you however prefer to have "latest and greatest" (I mean not playing it safe and installing the latest developer version) - then consider the potential issues with stability (though as a developer I try to exclude those as much as possible but you know - if developers write ideal code why QAs exist?). In that case connect to your Kodi box (usually SSH), go to the Kodi folder (usually called ".kodi"), there go to the plugins folder (usually called "addons"), and pull this plugin from git like that: `git clone https://github.com/Eugeniusz-Gienek/kodi_weather_ha.git weather.ha` - this will create the "weather.ha" folder (for compatibility with the Kodi repo naming) with the latest development version in it. Restart Kodi afterwards, and if the plugin shows up disabled - enable it in "My add-ons". In this case if you have any issues - you are more than welcome to put them in this repo "Issues" section - just don't report them to the Kodi community as they are responsible only for the version from their repo, and even then only partly. Anyways, that's it about installation.

# Setting up the weather in Home Assistant
If you already have weather in Home Assistant - skip this part, the plugin will find it.

Home Assistant weather is a thing which had recently gone through some changes and thus one might be confused of what is going on. The [official manual](https://www.home-assistant.io/integrations/weather/) describes how it works under the hood - quite comprehensive and useful if you'd like to dive into the details. Besides there exists quite nice [community manual](https://community.home-assistant.io/t/definitive-guide-to-weather-integrations/736419). For some it might be too technical though, so long story short.

Home Assistant gets the weather from integrations. These integrations create a weather entity in Home Assistant, its id starts with the word "weather" and a dot. Usually the integration uses the name of your location for it - so if you called your location "Home" (most common way of doing so) the entity will be, you guessed that, `weather.home`.

The simplest one is probably "Meteorologisk institutt (Met.no)": Settings > Devices and integrations > Add integration > search for Met.no. There are just 4 fields to fill in - "Name" (e.g. "Home"), "Latitude", "Longitude" and "Height above sea level". That's it.

The API itself - according to the [Home Assistant manual](https://www.home-assistant.io/integrations/api/) there should be an `api:` line in `configuration.yaml`. In practice it's part of the default configuration, so normally you don't need to do anything - I don't have it either and it works just fine.

# Setting up the plugin
Right after installing, the plugin asks by itself on the Kodi home screen: "Weather from Home Assistant isn't set up yet. Set it up now?" - press "Set it up" and you're in. If you missed that (or said "Not now"), open the plugin settings - either via Add-ons > My add-ons > Weather > Home Assistant Weather > Configure, or via Kodi Settings > Services > Weather - and press **Set up / fix weather**.

What happens then:
1. **Looking for Home Assistant.** Usually it's just found. If there is more than one you pick yours from the list. If nothing is found (see [troubleshooting](#troubleshooting) why that can happen) you type the address, e.g. `http://192.168.1.10:8123`. If you typed http and it's actually https, that gets fixed by itself. The other way round the plugin asks first, because everything would go unencrypted then.
2. **Certificate** (only if your Home Assistant uses https with its own certificate - self-signed or your own root CA). The plugin shows the beginning of the certificate's fingerprint (`3E:D6:F0:BE:...`) and asks if it should trust exactly this one. Compare it with what your browser shows for Home Assistant (click the padlock or the "not secure" warning next to the address, open the certificate, look for "SHA-256 fingerprint") or on Linux:
   `openssl s_client -connect YOUR-HA:8123 </dev/null 2>/dev/null | openssl x509 -noout -fingerprint -sha256`
   If it matches - "Trust it". If it doesn't - don't, smth is off.
3. **Log in.** Choose "With my phone (easiest)" and a QR code shows up. Scan it with the phone's camera or any QR code reader app - **not** the Kodi remote app. On the phone press "Continue to Home Assistant" and log in as you always do. When the phone says "Done!" you can put it away. No rush by the way, the code waits for hours - start, get distracted, make a coffee, come back, it's still there. Back on the remote cancels.
   Other options in the same menu: type or paste a token, or load it from a text file (USB stick, network share) - for those see [getting a token by hand](#getting-a-token-by-hand).
4. **Which weather.** If there is only one weather entity (or there's Home Assistant's default `weather.forecast_home`) it's used right away. Otherwise you choose, the broken ones are marked "not working right now". You can always change it later with "Another weather source".
5. **Kodi's weather.** If Kodi used some other weather service so far it asks if it should use Home Assistant instead. Then "All set - the weather is on its way" and that's it. Enjoy :)

The login the plugin creates shows up in Home Assistant under your profile > Security > Long-lived access tokens, named like `Kodi weather · Living room · #a1b2c3 · 2026-12-07 19:30` - the name of the Kodi (Kodi Settings > Services > General > Device name - worth setting if you have several of them), a short tag of this Kodi installation and when it was created. It's valid for 10 years. If you delete it, Kodi will ask you to log in again.

## Pressing the button again
The same button also checks everything and repairs whatever stopped working. If everything works it says so and offers to change something:
* **Another Home Assistant** - if you have more than one, or moved to a new one
* **Another weather source** - pick a different weather entity
* **Log in again** - a fresh login
* **Old Kodi logins** - every login creates a new token, so after reinstalling Kodi or the plugin a few times old ones pile up in Home Assistant. Here you can remove the ones not used anymore - you tick which ones, nothing is ticked upfront, and the one in use is never even listed. Logins of other Kodis are listed too (marked with their name and tag, this one says "this Kodi"), so look before you tick. Tokens you made by hand are never listed.

After a new login the plugin also notices if there are old logins of *this* Kodi lying around and asks if they should be removed - "Keep them" is the default, so just pressing OK changes nothing.

# When something changes later
There is a small background service in the plugin now. It fixes quietly what can be fixed without you and asks about the rest:

| What happened | What the plugin does |
|---|---|
| Home Assistant got a new IP address | finds it again (by its own id, never another Home Assistant) and follows it quietly |
| Home Assistant switched between http and https | fixes the address quietly |
| The weather entity got renamed and there is only one (or only one that works) | switches to it quietly |
| The login isn't accepted anymore (token deleted, Home Assistant reinstalled...) | asks "Log in again now?" |
| The certificate changed | asks, shows the new fingerprint |
| The weather entity is gone and there are several others | asks which one |
| The weather in Home Assistant is broken for a few hours and there is another one that works | asks if it should switch |
| Home Assistant doesn't answer, but there is one somewhere else on the network | asks if it should use that one |
| Home Assistant is switched off / restarting | nothing for the first minutes (updates take a while), then a short notification. The last weather stays on screen up to 12 hours |
| Home Assistant switched from http to https | fixes the address quietly |
| Home Assistant switched from https to http | asks first, as everything would go unencrypted then |

About those questions: they only come when nobody is busy - on the home screen, nothing playing, no other window open, screensaver off. Each one at most once per Kodi start, "Not now" means until the next start. The "Fix it" button is already selected so OK is enough, and it opens the setup right at the step that fixes it. If something starts playing while a question is waiting (e.g. from a phone remote app) the question goes away and comes back later.

Don't like things being fixed behind your back? Switch off "Fix problems by itself" (see [settings](#debug)) - then the quiet fixes become questions too.

# Settings
The settings are split into three categories. Some of them are only visible on higher settings levels - the level button is in the bottom left corner of the settings window (Basic / Standard / Advanced / Expert).

## General
* **Set up / fix weather** - the button described above
* **Location title displayed** - the name of your location shown in Kodi. The setup fills it in from Home Assistant's location name if you haven't set your own.
* **Use HA location name** (Standard level) - if checked, the name of the weather entity from Home Assistant is shown instead of the previous field

## Connection
All of these are on the Expert level - normally the setup button fills them in and there's no need to touch them. They're still there for those who like doing things by hand (I know you exist).
* **Home Assistant Server URL** - includes protocol and port, e.g. `http://myhomeassistantserver.local:8123`. The port is 8123 by default but you might have changed it - if you did, you know it is different, of course.
* **Home Assistant Long Live Token** - the API key, see [getting a token by hand](#getting-a-token-by-hand)
* **Weather Forecast Entity ID** - e.g. `weather.home`
* **Sun Entity ID** - optional, used only for sunrise, sunset and the night icons. If you didn't change it it's called `sun.sun`
* **Check SSL certificate** - leave it on. If your Home Assistant uses its own certificate (self-signed or your own root CA) the setup button can trust exactly that one certificate - which is way safer than switching the check off for everything. Remember the custom RootCA thing which was going to be addressed "later. Probably. Hopefully."? Well, it was :) Btw the reason it never worked even though the OS said the certificate was valid: the plugin doesn't use the OS list of trusted certificates but its own one, so your own root CA simply wasn't in there.

### The manual way (Expert level)
Everything still works the old way too: switch the settings level to Expert and fill in the connection fields yourself. The token is quite a long and messy string, so typing it on the TV via remote is not much fun - pasting it via a smartphone remote app helps, or put it in a text file and use "Load the token from a file" in the setup. Unless you want to type every single character. Up to you anyways, I am not telling you what to do.

#### Getting a token by hand
1. Open the Home Assistant web interface in a browser.
2. In the bottom left corner there will be a button with your Home Assistant username and avatar if you had set it. Click that.
3. In the top part of the interface there will be two tabs - "General" and "Security". Navigate to "Security"
4. The bottom section of this tab will be called smth like "Long-lived access tokens". At the bottom of it there will be a button "Create token". Click that.
5. It will ask for a token name. Enter smth sensible there. After that you will get a token. Copy it somewhere 'cause as soon as you press "okay" you won't be able to read it / copy it anymore. If you accidentally missed that - remove the token, create a new one and this time don't forget to copy it. Plugin updates don't override it.

#### Finding the weather entity id
1. In the Home Assistant web interface navigate to 'Settings' > 'Devices and integrations'
2. In the top part of the screen there will be the 'Entities' tab - usually the third one. Click that.
3. Find the entities for which the 'Entity identifier' starts with 'weather.'. Easiest is to filter by domain: press "Filters" to the left of the search bar, clear the filters already in place (the icon with "x" next to "Filters") and in the section called "Domain" select "Weather". You need the entity id.

## Debug
* **Remove seconds** (Standard level) - shows times without seconds
* **Do not inform about errors** (Advanced level) - no pop-ups about problems at all, not even the questions. They are still written to the log.
* **Enable logging** (Advanced level) - writes more details to Kodi's log. Problems are always logged anyway. If that sounds like gibberish to you - just leave it unchecked.
* **Request attempts** (Expert level) - how many times to ask Home Assistant before giving up
* **Fix problems by itself** (Expert level) - on by default. Switched off, the plugin doesn't change anything behind your back - the quiet fixes from the table above become questions instead.

# Troubleshooting
**The setup doesn't find my Home Assistant.** Home Assistant announces itself on the network and the plugin listens for that. That doesn't work if Home Assistant runs in Docker without host networking, or sits in a different network / VLAN than Kodi. Just type the address then - everything else works the same.

**The phone can't open the page after scanning the code.** The page comes from Kodi itself, so the phone has to be in the same network as Kodi - check it's on your Wi-Fi and not on mobile data. A firewall on the Kodi box can block it too. And it has to be the camera or a QR reader app - the Kodi remote app can't open it. If nothing helps - choose "Type or paste a token" or "Load the token from a file" instead.

**The phone says "This link is old".** Scan the code Kodi shows right now - every setup run makes a new one.

**The certificate fingerprint doesn't match.** Don't trust it. Either you're not talking to your Home Assistant or the certificate was replaced - check on the Home Assistant side first.

**The weather is marked "not working right now".** That's the weather integration in Home Assistant having a problem (e.g. the weather service it uses is down) - check it in Home Assistant. Usually it fixes itself.

**Something else.** Switch on "Enable logging", reproduce the problem and put an issue in this repo's "Issues" section together with the log - [here](https://kodi.wiki/view/Log_file) is where Kodi keeps it.

# Extra: Weather on Your phone
The official Kodi remote app Kore doesn't have a weather page. If You'd like one, have a look at [Kinopilot](https://github.com/Eugeniusz-Gienek/kinopilot) - my fork of Kore. It shows the weather from Kodi's weather add-on (this one, or any other) and lets You switch the provider and location right from the phone. And some other useful bits on top, e.g. no more replaced playlist after one careless tap in Files, or live technical details of what's playing.