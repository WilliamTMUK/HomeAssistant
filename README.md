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

**Automations**

| Name | Entity ID | Status | Labels | Mode |
| --- | --- | --- | --- | --- |
| EV - R5 Charging Tracker | `automation.ev_r5_charging_tracker` | Enabled | Renault 5 | Queued |
| EV - R5 Load Pending Charging Session | `automation.ev_r5_load_pending_charging_session` | Enabled | Renault 5 | Restart |
| EV - R5 Public Charging Finished | `automation.ev_r5_public_charging_finished` | Enabled | R5 – Public Charging, Renault 5 | Single |
| EV - R5 Public Charging Started | `automation.ev_r5_public_charging_started` | Enabled | R5 – Public Charging, Renault 5 | Single |
| EV - R5 Record Public Charging Receipt | `automation.ev_r5_record_public_charging_receipt` | Enabled | Renault 5 | Single |
| EV - R5 Refresh Pending Charging Sessions | `automation.ev_r5_refresh_pending_charging_sessions` | Enabled | Renault 5 | Queued |
| EV - Sync Home Charging Tariff | `automation.ev_sync_home_charging_tariff` | Enabled | — | Restart |
| Kitchen - Bin Collection Reminder | `automation.kitchen_bin_collection_reminder` | Enabled | — | Single |

**Helpers**

| Name | Entity ID | Type | Labels |
| --- | --- | --- | --- |
| R5 Battery Capacity | `input_number.r5_battery_capacity` | Input Number | Renault 5 |
| R5 Charging Efficiency | `input_number.r5_charging_efficiency` | Input Number | Renault 5 |
| R5 Home Charging Cost - Internal Counter | `input_number.r5_home_cost_total` | Input Number | R5 – Home Charging, R5 – Internal Storage, Renault 5 |
| R5 Home Charging Cost - Lifetime | `sensor.r5_home_cost_total` | Template | R5 – Home Charging, Renault 5 |
| R5 Home Charging Energy - Internal Counter | `input_number.r5_home_energy_total` | Input Number | R5 – Home Charging, R5 – Internal Storage, Renault 5 |
| R5 Home Charging Energy - Lifetime | `sensor.r5_home_energy_total` | Template | R5 – Home Charging, Renault 5 |
| R5 Home Charging Rate | `input_number.r5_home_charging_rate` | Input Number | R5 – Home Charging, Renault 5 |
| R5 Public Active Session - Internal Data | `input_text.r5_public_active_session` | Input Text | R5 – Internal Storage, R5 – Public Charging, Renault 5 |
| R5 Public Charging Cost - Internal Counter | `input_number.r5_public_cost_total` | Input Number | R5 – Internal Storage, R5 – Public Charging, Renault 5 |
| R5 Public Charging Cost - Lifetime | `sensor.r5_public_cost_total` | Template | R5 – Public Charging, Renault 5 |
| R5 Public Charging Energy - Internal Counter | `input_number.r5_public_energy_total` | Input Number | R5 – Internal Storage, R5 – Public Charging, Renault 5 |
| R5 Public Charging Energy - Lifetime | `sensor.r5_public_energy_total` | Template | R5 – Public Charging, Renault 5 |
| R5 Public Charging Estimated Energy - Internal Counter | `input_number.r5_public_estimated_energy_total` | Input Number | R5 – Internal Storage, R5 – Public Charging, Renault 5 |
| R5 Public Session Active | `input_boolean.r5_public_session_active` | Input Boolean | R5 – Internal Storage, R5 – Public Charging, Renault 5 |
| R5 Public Session Cost | `input_number.r5_public_session_cost` | Input Number | R5 – Internal Storage, R5 – Public Charging, Renault 5 |
| R5 Public Session Energy | `input_number.r5_public_session_energy` | Input Number | R5 – Internal Storage, R5 – Public Charging, Renault 5 |
| R5 Public Session Pending | `input_boolean.r5_public_session_pending` | Input Boolean | R5 – Internal Storage, R5 – Public Charging, Renault 5 |
| R5 Public Session Provider | `input_text.r5_public_session_provider` | Input Text | R5 – Internal Storage, R5 – Public Charging, Renault 5 |
| R5 Public Session Selector | `input_select.r5_public_session_selector` | Input Select | R5 – Internal Storage, R5 – Public Charging, Renault 5 |
| R5 Public Session Starting Battery (%) | `input_number.r5_public_session_start_battery` | Input Number | R5 – Internal Storage, R5 – Public Charging, Renault 5 |
| R5 Public Session Starting Energy | `input_number.r5_public_session_start_energy` | Input Number | R5 – Internal Storage, R5 – Public Charging, Renault 5 |
| R5 Record Public Charging Session | `input_button.r5_record_public_session` | Input Button | R5 – Public Charging, Renault 5 |
| R5 Unclassified Charging Cost - Internal Counter | `input_number.r5_unclassified_cost_total` | Input Number | R5 – Internal Storage, Renault 5 |
| R5 Unclassified Charging Energy - Internal Counter | `input_number.r5_unclassified_energy_total` | Input Number | R5 – Internal Storage, Renault 5 |
