# Home Assistant Dashboard & ESP32 Stuff
This is the code for my Home Assistant Dashboard for my Renault 5 EV and the ESP32 display, which does a bunch of cool stuff, including:

- Shows all the obvious stuff like charge status, range, etc

- Basic controls for things like HVAC

- Tracks power usage tied in to the Octopus Home Mini and tarriff so I can keep track of how much I owe back to the person who pays the electricity bill ;)

- Also helpfully throws the bin collection info onto the screen the day before they're due out, since it's in the kitchen...

## Requirements
- What isn't included here is all the sensors and helpers behind the scenes. Feed this code into AI and ask it to help and it should do a relatively good job of getting things more suited to your HA install...

- The miniHA code is for [this](https://www.amazon.co.uk/dp/B0HC6QDQDN) (I called the ESP32 device miniHA as it's small and shows things from Home Assistant).

- Network wise, I put mine on an IoT SSID which is firewalled so it has a static DHCP reservation in UniFi and some firewall rules to allow Home Assistant to see it (and vice versa), but this is probably overkill for most people.

In Home Assistant, I have:

**Marketplace**
- [Mushroom](https://github.com/piitaya/lovelace-mushroom)
- [ApexCharts](https://github.com/RomRider/apexcharts-card)
- [Config Template Card](https://github.com/iantrich/config-template-card)
- [Octopus Energy](https://github.com/BottlecapDave/HomeAssistant-OctopusEnergy)
- [Waste Collection Schedule](https://github.com/mampfes/hacs_waste_collection_schedule)
- [Catppuccin Theme](https://github.com/catppuccin/home-assistant)

**Apps**
- [ESPHome Device Builder](https://esphome.io/install/getting-started/)
- [Scrypted](https://www.scrypted.app/)
- [File Explorer](https://github.com/hassio-addons/app-file-explorer)

**Integrations**
- [ESPHome](https://www.home-assistant.io/integrations/esphome/)
- [Electricity Maps](https://www.home-assistant.io/integrations/co2signal/)
- [Renault](https://www.home-assistant.io/integrations/renault/)
- [Local To-Do](https://www.home-assistant.io/integrations/local_todo/)
