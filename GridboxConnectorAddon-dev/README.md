# Viessmann Gridbox Connector

> **Deprecated:** This MQTT add-on is being phased out. E.ON Home users should [switch to gridX GridBox via HACS / Marketplace](https://github.com/unl0ck/homeassistant-addon-viessmann-gridbox#migrate-to-gridx-gridbox).

**Not an Official Viessmann Addon**

_Fetch live data from your Viessmann Gridbox_

![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]
![Supports armhf Architecture][armhf-shield]
![Supports armv7 Architecture][armv7-shield]

[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[armhf-shield]: https://img.shields.io/badge/armhf-yes-green.svg
[armv7-shield]: https://img.shields.io/badge/armv7-yes-green.svg

# Supported Values
The Overview splitted in PV and Battery
## Battery Summery
* power
* capacity
* stateOfCharge

## Each Battery
* power
* capacity
* stateOfCharge

## Consumption
* production
* grid
* photovoltaic
* consumption
* totalConsumption
* directConsumptionHousehold
* directConsumptionHeatPump
* directConsumptionRate
* selfSupply
* selfConsumptionRate
* selfSufficiencyRate
