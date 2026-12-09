Dimmer Thermostat

<img src="custom_components/dimmer_thermostat/brand/icon.png" alt="" width="96" align="center">

PI temperature control for dimmable heaters in Home Assistant. Designed for reptile basking and infrared lamps, but works with any variable-output heat source.

Features
PI temperature control with adjustable gains and output limits.
Supports dimmable light, number and input_number entities.
Optional backup temperature sensor.
Standard Home Assistant climate entity.
Sensor, over-temperature and dimmer failure protection.
Installation
HACS (recommended)

Available in the Marketplace (previously HACS) default repository list.

Marketplace (previously HACS) → search Dimmer Thermostat → Download.
Restart Home Assistant.
Settings → Devices & services → Add integration → Dimmer Thermostat.

If unavailable in search, add the custom repository:

Marketplace → ⋮ (top right) → Custom repositories.
Repository: https://github.com/geirskogul/dimmer-thermostat
Category: Integration.
Download, restart and add the integration.

**Manual**

Copy custom_components/dimmer_thermostat/ into config/custom_components/ and restart Home Assistant.

**Configuration**

The setup flow asks for a temperature sensor, optional backup sensor, dimmer, target temperature and maximum output.

Creates a climate entity and three sensors: output percentage, PI integral and controller status.

Any Home Assistant temperature sensor and dimmer entity of the supported types can be used, including Wi-Fi, Zigbee, Z-Wave and Matter devices.

With two sensors, the higher reading always takes priority. If one fails, the other continues controlling; if both fail, heating switches off.

Use Reconfigure to change sensors or dimmer, and Configure to adjust regulation, limits and safety.

**Safety**

Invalid, unavailable or stale sensors trigger a shutdown.
Temperature above setpoint plus safety margin triggers a shutdown.
Safety cuts always command zero output, regardless of minimum output settings.
Unresponsive dimmers trigger notifications and automatic retries.
Sustained maximum output without reaching target triggers a notification.
Removing or unloading the integration switches the dimmer off.

Hardware protection is essential: a wireless disconnection can leave a dimmer holding its last output. Install an independent mechanical thermostat or thermal cutoff inline with the heater.

**For animal enclosures, a dedicated dimming reptile thermostat (Herpstat, Vivarium Electronics or Habistat) is recommended as the primary controller.**

**Requirements**

Home Assistant 2025.8 or newer.

**Development**
```
sh
pip install -r requirements_test.txt
pytest
```

Tests, hassfest and Marketplace (previously HACS) validation run on every push.

**Licence**

MIT
