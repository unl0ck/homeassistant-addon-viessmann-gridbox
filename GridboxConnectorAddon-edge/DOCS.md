# Home Assistant Add-on: GridboxConnector

> **Deprecated:** This MQTT add-on is being phased out. E.ON Home users should [switch to gridX GridBox via HACS / Marketplace](https://github.com/unl0ck/homeassistant-addon-viessmann-gridbox#migrate-to-gridx-gridbox).

Fetch your Energy data from the Eon Gridbox Cloud

## How to use

### Prerequisite

Installed and Setup MQTT-Broker

### Configuration

Enter your Gridbox Credentials in the Configuration
use your credentials from the Eon Gridbox Webseite https://eon.gridx.de/login

```yml
username: email
password: password
wait_time: timeout when will refresh
OverrideMqttUser: Mqtt user
OverrideMqttPw: Mqtt password
OverrideMqttServer: Mqtt Server
OverrideMqttPort: Mqtt Port
log_level: select one of this(TRACE|DEBUG|INFO|WARN|ERROR)
enable_telemetry: Send to logfire logs and exceptions
```

if you use an custom setup MQTT-Broker so you can add in the Addon the MQTT settings

_Remember you have to restart the Addon after changed the Credentials_

### Result

If you setup your correct credentials you will see

![GridboxConnector Result](images/sensor_overview.png)
