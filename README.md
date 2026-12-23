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

Get AI to help with these if you want to replicate what I have...
- EV - R5 Charging Tracker
- EV - R5 Load Pending Charging Session
- EV - R5 Public Charging Finished
- EV - R5 Public Charging Started
- EV - R5 Record Public Charging Receipt
- EV - R5 Refresh Pending Charging Sessions
- EV - Sync Home Charging Tariff
- Kitchen - Bin Collection Reminder

**Helpers**

Get AI to help with these if you want to replicate what I have...
| Name | Entity ID | Type |
| --- | --- | --- |
| miniHA R5 Bin Colour | `sensor.miniha_r5_bin_colour` | Template |
| miniHA R5 Bin Date | `sensor.miniha_r5_bin_date` | Template |
| miniHA R5 Bin Message | `sensor.miniha_r5_bin_message` | Template |
| miniHA R5 Bin Reminder | `binary_sensor.miniha_r5_bin_reminder` | Template |
| R5 Available Battery Energy | `sensor.r5_available_battery_energy` | Template |
| R5 Battery Capacity | `input_number.r5_battery_capacity` | Input number |
| R5 Charging Cost Total | `sensor.r5_charging_cost_total` | Template |
| R5 Charging Efficiency | `input_number.r5_charging_efficiency` | Input number |
| R5 Charging Energy Total | `sensor.r5_charging_energy_total` | Template |
| R5 Charging Location | `sensor.r5_charging_location` | Template |
| R5 Home Charging Rate | `input_number.r5_home_charging_rate` | Input number |
| R5 Home Cost Last Month | `sensor.r5_home_cost_last_month` | Template |
| R5 Home Cost Total | `input_number.r5_home_cost_total` | Input number |
| R5 Home Cost Total | `sensor.r5_home_cost_total` | Template |
| R5 Home Energy Last Month | `sensor.r5_home_energy_last_month` | Template |
| R5 Home Energy Total | `input_number.r5_home_energy_total` | Input number |
| R5 Home Energy Total | `sensor.r5_home_energy_total` | Template |
| R5 Lease Mileage Buffer | `sensor.r5_lease_mileage_buffer` | Template |
| R5 Lease Mileage Percentage | `sensor.r5_lease_mileage_percentage` | Template |
| R5 Lease Mileage Remaining | `sensor.r5_lease_mileage_remaining` | Template |
| R5 Lease Mileage Target | `sensor.r5_lease_mileage_target` | Template |
| R5 Lease Mileage Used | `sensor.r5_lease_mileage_used` | Template |
| R5 Odometer Miles | `sensor.r5_odometer_miles` | Template |
| R5 Public Active Session | `input_text.r5_public_active_session` | Input text |
| R5 Public Charging History | `sensor.r5_public_charging_history` | Template |
| R5 Public Cost Last Month | `sensor.r5_public_cost_last_month` | Template |
| R5 Public Cost Total | `input_number.r5_public_cost_total` | Input number |
| R5 Public Cost Total | `sensor.r5_public_cost_total` | Template |
| R5 Public Energy Last Month | `sensor.r5_public_energy_last_month` | Template |
| R5 Public Energy Total | `input_number.r5_public_energy_total` | Input number |
| R5 Public Energy Total | `sensor.r5_public_energy_total` | Template |
| R5 Public Estimated Energy Total | `input_number.r5_public_estimated_energy_total` | Input number |
| R5 Public Session Active | `input_boolean.r5_public_session_active` | Input boolean |
| R5 Public Session Cost | `input_number.r5_public_session_cost` | Input number |
| R5 Public Session Energy | `input_number.r5_public_session_energy` | Input number |
| R5 Public Session Pending | `input_boolean.r5_public_session_pending` | Input boolean |
| R5 Public Session Provider | `input_text.r5_public_session_provider` | Input text |
| R5 Public Session Selector | `input_select.r5_public_session_selector` | Input select |
| R5 Public Session Start Battery | `input_number.r5_public_session_start_battery` | Input number |
| R5 Public Session Start Energy | `input_number.r5_public_session_start_energy` | Input number |
| R5 Public Session Unit Rate | `sensor.r5_public_session_unit_rate` | Template |
| R5 Range Miles | `sensor.r5_range_miles` | Template |
| R5 Record Public Charging Session | `input_button.r5_record_public_session` | Input button |
| R5 Unclassified Cost Total | `input_number.r5_unclassified_cost_total` | Input number |
| R5 Unclassified Energy Total | `input_number.r5_unclassified_energy_total` | Input number |
| r5_home_cost_daily | `sensor.r5_home_cost_daily` | Utility Meter |
| r5_home_cost_monthly | `sensor.r5_home_cost_monthly` | Utility Meter |
| r5_home_cost_weekly | `sensor.r5_home_cost_weekly` | Utility Meter |
| r5_home_cost_yearly | `sensor.r5_home_cost_yearly` | Utility Meter |
| r5_home_energy_daily | `sensor.r5_home_energy_daily` | Utility Meter |
| r5_home_energy_monthly | `sensor.r5_home_energy_monthly` | Utility Meter |
| r5_home_energy_weekly | `sensor.r5_home_energy_weekly` | Utility Meter |
| r5_home_energy_yearly | `sensor.r5_home_energy_yearly` | Utility Meter |
| r5_public_cost_daily | `sensor.r5_public_cost_daily` | Utility Meter |
| r5_public_cost_monthly | `sensor.r5_public_cost_monthly` | Utility Meter |
| r5_public_cost_weekly | `sensor.r5_public_cost_weekly` | Utility Meter |
| r5_public_cost_yearly | `sensor.r5_public_cost_yearly` | Utility Meter |
| r5_public_energy_daily | `sensor.r5_public_energy_daily` | Utility Meter |
| r5_public_energy_monthly | `sensor.r5_public_energy_monthly` | Utility Meter |
| r5_public_energy_weekly | `sensor.r5_public_energy_weekly` | Utility Meter |
| r5_public_energy_yearly | `sensor.r5_public_energy_yearly` | Utility Meter |
