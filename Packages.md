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

This package exposes a [universal media player](https://www.home-assistant.io/integrations/universal/) to give one main `media_player` entity for the Bedroom Roku TV. Combining the normal Roku `media_player` with the specific Plex player gives the most correct status and controls.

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

### [`donut_delivery`](https://github.com/corbanmailloux/home-assistant-configuration/blob/master/packages/donut_delivery.yaml)

A silly project I made to test out notification frameworks a long time ago. I'm not sure it even still works.

![Screenshot of the Donut Delivery UI](https://user-images.githubusercontent.com/2474463/78613725-88655500-783a-11ea-946c-3030e6cabdff.png)

### [`google_home`](https://github.com/corbanmailloux/home-assistant-configuration/blob/master/packages/google_home.yaml)

With 5 Google Home Minis in the apartment, this package contains some easier ways to work with them. 
- A [universal media player](https://www.home-assistant.io/integrations/universal/) combines them to one `media_player` entity that I can show in Lovelace. The main `media_player` will function as whichever Google Home is currently playing or paused.
![Screenshot of Lovelace media player](https://user-images.githubusercontent.com/2474463/78614422-856b6400-783c-11ea-9b69-107c9b0fb418.png)

- Some fun scripts to make it easier to sent TTS data to a specific Google Home.
![Screenshot of "Make the Homes Speak" card](https://user-images.githubusercontent.com/2474463/78614312-3a515100-783c-11ea-8436-afa1903ff119.png)

- A script to set each Google Home Mini to a preset volume level. This is useful before attempting to play music or podcasts on all devices. Because we may have set the volume manually on any of them, this sets everything back to a known-good volume balance.
![Screenshot of volume control card](https://user-images.githubusercontent.com/2474463/78614691-44c01a80-783d-11ea-867d-7f6a001c2398.png)

Depends on:
- `tts.google_cloud_say` - [Google Cloud TTS docs](https://www.home-assistant.io/integrations/google_cloud/)
- [Google Cast integration docs](https://www.home-assistant.io/integrations/cast/) (auto-discovered)

### [`home_away_mode`](https://github.com/corbanmailloux/home-assistant-configuration/blob/master/packages/home_away_mode.yaml)

We wanted a simple, boolean indication of if anyone is actually home. In most cases, we realized it didn't matter _who_ was in the house; if someone is there, we have a basic set of actions that should be taken. This also exposes `input_boolean.home_occupied` and `binary_sensor.home_occupied` to use in many automations.

The home can be set to occupied by:
- Opening an entry door
- Having either of the members of the household be home for at least 5 minutes
- Pressing the "on" button on the [IKEA Trådfri switch](https://www.ikea.com/us/en/p/tradfri-wireless-dimmer-white-10408598/) at the front door

The home can be set as unoccupied by:
- Pressing the "off" button on the [IKEA Trådfri switch](https://www.ikea.com/us/en/p/tradfri-wireless-dimmer-white-10408598/) at the front door
- Having no one be home for at least 60 minutes

This package also contains automations that run when the occupancy changes at home. For example, when someone gets home, turn on a light and play a pleasant "welcome home" message (but only if it wouldn't interrupt something playing).
When leaving, turn everything off, set the thermostat accordingly, and optionally run the vacuum.

Depends on:
- [Zigbee2MQTT](https://www.zigbee2mqtt.io) for the IKEA switch

### [`litter_box_reminder`](https://github.com/corbanmailloux/home-assistant-configuration/blob/master/packages/litter_box_reminder.yaml)

We have cats (Sasha and Maya). For the evening litter box clean, either Maggie or me might get around to it. To remind us and to avoid duplicate efforts, both adult's phones are notified at 7PM. If either notification is acknowledged and dismissed, remove the notification from both phones.

![Screenshot of Android notification](https://user-images.githubusercontent.com/2474463/78616043-20663d00-7841-11ea-980e-5139cbc38e6e.png)

Depends on:
- [Home Assistant Companion](https://play.google.com/store/apps/details?id=io.homeassistant.companion.android), the official Android app