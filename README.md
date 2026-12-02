# Home Assistant Viessmann Gridbox Addons

> **Deprecated:** The stable, dev and edge MQTT add-ons are being phased out. For E.ON Home accounts, switch to [gridX GridBox](https://github.com/unl0ck/ha-gridbox), a Home Assistant integration that does not require MQTT. E.ON Home is currently the only supported provider.

## Migrate to gridX GridBox

1. [Open gridX GridBox in the Marketplace](https://my.home-assistant.io/redirect/marketplace_repository/?owner=unl0ck&repository=ha-gridbox&category=integration) and install it. If it is not listed, add `https://github.com/unl0ck/ha-gridbox` as a custom repository of type **Integration** in HACS / Marketplace.
2. [Set up the integration](https://my.home-assistant.io/redirect/config_flow_start/?domain=gridx_gridbox) with your E.ON Home account and verify that the sensors update.
3. The new sensors do not replace MQTT entities automatically. Update your dashboards and automations. In the Energy dashboard, replace the old meters rather than adding the new ones alongside them, to avoid double counting.
4. Once you have verified the switch, stop the old add-on and disable **Start on boot**. Leave your MQTT broker running if other devices use it.

## Legacy add-on installation

[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[armhf-shield]: https://img.shields.io/badge/armhf-yes-green.svg
[armv7-shield]: https://img.shields.io/badge/armv7-yes-green.svg

![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]
![Supports armhf Architecture][armhf-shield]
![Supports armv7 Architecture][armv7-shield]

**Not an official Viessmann Addon**

Get your Gridbox Data via MQTT to your Home Assistant Server

[![Open your Home Assistant instance and show the add add-on repository dialog with a specific repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Funl0ck%2Fhomeassistant-addon-viessmann-gridbox)

## Add-ons

### [Viessmann Gridbox Connector](./GridboxConnectorAddon)

### [Viessmann Gridbox Connector (Dev)](./GridboxConnectorAddon-dev)

### [Viessmann Gridbox Connector (Edge)](./GridboxConnectorAddon-edge)
