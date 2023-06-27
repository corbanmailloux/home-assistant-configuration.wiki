In most cases, I've organized my configuration to use [packages](https://www.home-assistant.io/docs/configuration/packages/). This allows me to put all of the relevant devices, automations, scripts, etc. in one file for a given project. It also simplifies sharing the configuration because a reader doesn't have to copy parts from multiple files.

## Packages

### [`bedroom_fairy_lights`](https://github.com/corbanmailloux/home-assistant-configuration/blob/master/packages/bedroom_fairy_lights.yaml)
In my bedroom, I have [fairy lights](https://www.amazon.com/gp/product/B01K48MJ8I/) mounted on the headboard. These lights are integrated with a [custom ESPHome board using an ESP32 chip](https://github.com/corbanmailloux/home-assistant-configuration/blob/master/esphome/fairy_lights_32.yaml) to provide a `light` entity to HASS.

This simple package just provides an auto-off automation for these lights. See also `bedroom_light_alarm` below.


### [`bedroom_light_alarm`](https://github.com/corbanmailloux/home-assistant-configuration/blob/master/packages/bedroom_light_alarm.yaml)

(See also `bedroom_fairy_lights`.)

Every weekday morning, this package slowly raises the brightness of our headboard lights in the bedroom over a configurable time window. 

![Screenshot of the Sunrise Alarm UI.](https://user-images.githubusercontent.com/2474463/78585258-86ce6980-7807-11ea-96c7-80b0e37263e2.png)

Depends on:
- [`binary_sensor.workday_sensor`](https://github.com/corbanmailloux/home-assistant-configuration/blob/master/binary_sensor/workday.yaml) - [Workday sensor docs](https://www.home-assistant.io/integrations/workday/)
- [`sensor.time`](https://github.com/corbanmailloux/home-assistant-configuration/blob/master/sensor/date_and_time.yaml) - [Time & Date sensor docs](https://www.home-assistant.io/integrations/time_date/)
- [`input_boolean.vacation_mode`](https://github.com/corbanmailloux/home-assistant-configuration/blob/master/packages/vacation_mode.yaml#L1-L4)


### [`bedroom_tv`](https://github.com/corbanmailloux/home-assistant-configuration/blob/master/packages/bedroom_tv.yaml)

This package exposes a [universal media player](https://www.home-assistant.io/integrations/universal/) to give one main `media_player` entity for the Bedroom Roku. Combining the normal Roku `media_player` with the specific Plex player gives the most correct status and controls.

![Screenshot of Bedroom Roku Remote](https://user-images.githubusercontent.com/2474463/78612279-f019a100-7836-11ea-9e41-c2a0b4535313.png)

Depends on:
- `media_player.bedroom_roku` - [Roku integration docs](https://www.home-assistant.io/integrations/roku/)
- `media_player.plex_bedroom_tv` - [Plex integration docs](https://www.home-assistant.io/integrations/plex/)
- [Roku Remote Custom Card](https://github.com/iantrich/roku-card)


### [`bedside_button_1_maggie`](https://github.com/corbanmailloux/home-assistant-configuration/blob/master/packages/bedside_button_1_maggie.yaml) and [`bedside_button_2_corban`](https://github.com/corbanmailloux/home-assistant-configuration/blob/master/packages/bedside_button_2_corban.yaml)

On each side of the bed, we have Zigbee remotes customized for each of us.

Maggie's remote is a [5-button IKEA Trådfri remote](https://www.ikea.com/us/en/p/tradfri-remote-control-00443130/) with these button mappings:
- Power: Toggle the bedroom light
- Up click: Brighten bedroom light
- Up hold: Set bedroom light to full brightness
- Down click: Dim bedroom light
- Down hold: Set bedroom light to minimum brightness (but still on)
- Left click: Toggle the bedroom fan
- Right click: 3-state toggle for the headboard fairy lights

Corban's button is a [single-button Xiaomi Aqara wireless switch](https://www.zigbee2mqtt.io/devices/WXKG11LM.html) with these button mappings:
- Click: 3-state toggle for the headboard fairy lights
- Double-click: Toggle the bedroom fan
- Hold: Turn everything off

Depends on:
- [Zigbee2MQTT](https://www.zigbee2mqtt.io)


### [`litter_box_reminder`](https://github.com/corbanmailloux/home-assistant-configuration/blob/master/packages/litter_box_reminder.yaml)

We have cats ([Sasha and Maya](https://www.instagram.com/theladies_sashaandmaya/)). The litter box needs to be cleaned each day, and either human member of the household might get around to it. To remind us and to avoid duplicate efforts, both of our phones are notified at 7PM. If either notification is acknowledged and dismissed, remove the notification from both phones.

![Screenshot of Android notification](https://user-images.githubusercontent.com/2474463/78616043-20663d00-7841-11ea-980e-5139cbc38e6e.png)

Depends on:
- Home Assistant Companion, the official app - [Android](https://play.google.com/store/apps/details?id=io.homeassistant.companion.android), [iOS](https://apps.apple.com/us/app/home-assistant/id1099568401?ls=1)


### [`nas`](https://github.com/corbanmailloux/home-assistant-configuration/blob/master/packages/nas.yaml)

We have a Synology DS1019+ NAS device set up as a Plex media server and auto-downloader.
When this system is downloading content, it could potentially slow down other devices on the network. I could put a simple schedule in place to avoid that, but automation is more fun.
Here are the download rules:
- If no one is home, download at full speed.
- If someone is home but it's overnight, download at full speed.
- If someone is home and it's during the normally-awake hours, throttle the download speed.

This package also exposes an `input_select` to manually change the download mode (including pausing downloads), and an `input_boolean` to disable the automatic rules above. This is especially useful when I'm working on the NAS and want to pause all downloads for multiple days.

![Screenshot of NAS control card](https://user-images.githubusercontent.com/2474463/78738603-41518f80-7920-11ea-808d-a57ab4af2726.png)

Depends on:
- [Plex integration](https://www.home-assistant.io/integrations/plex/)
- [NZBGet integration](https://www.home-assistant.io/integrations/nzbget/)


### [Window - HVAC Interlock](https://github.com/corbanmailloux/home-assistant-configuration/blob/master/packages/window_hvac_interlock.yaml)

With a smart thermostat and a couple door/window sensors, this package ensures that we aren't running the heat or air conditioning while a window is open. It's built using a state machine, roughly matching this flow:
![State Machine Diagram](https://user-images.githubusercontent.com/2474463/135375981-b2ff5633-abd1-40fe-8877-cc603296eef1.png)

This is more complicated than it could be, but I didn't want the HVAC to automatically come back on right when everything is closed. Instead, I display a dynamic card on the wall display with two options: dismiss or reset the HVAC to its previous state.
![Screenshot of reminder card](https://user-images.githubusercontent.com/2474463/135376277-77cc1acd-c38b-429f-8d9b-d50f0cca72c8.png)
