
# Philips AC2889 HTTP

Home Assistant custom integration for controlling the **Philips AC2889/10 air purifier** over HTTP.

This integration is based on the [`py-air-control`](https://github.com/rgerganov/py-air-control) Python library and communicates with the air purifier directly over the local network.

## Features

* Control the Philips AC2889/10 over HTTP
* Local network communication
* No cloud connection required
* Integration with Home Assistant
* Device configuration through the Home Assistant UI
* Remaining time until filter cleaning or replacement

## Supported Device

Currently supported:

* **Philips AC2889/10**

Other Philips air purifier models may work with `py-air-control`, but they have not been tested with this integration.

## Installation

### Home Assistant Marketplace

This integration is available directly in the Home Assistant Marketplace.

No custom repository needs to be added.

1. Find the integration

Open Settings → Marketplace and search for:

Philips AC2889 HTTP

2. Install the integration

Open the integration and click Download.

3. Restart Home Assistant

After the installation is complete, restart Home Assistant if required.

Then go to:

Settings → Devices & services → Add Integration

Search for:

Philips AC2889 HTTP

Select the integration and follow the configuration steps.

You can also use the button below to open the integration setup directly in your Home Assistant instance:

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=philips_ac2889_http)

### Manual installation

Download the repository as a ZIP file and extract it. Open the extracted repository and copy:

custom_components/philips_ac2889_http/

Paste the folder into:

/config/custom_components/

The final structure should be:

config/
 └── custom_components/
      └── philips_ac2889_http/
           ├── __init__.py
           ├── manifest.json
           ├── config_flow.py
           └── ...

Restart Home Assistant. Go to Settings → Devices & services → Add Integration. Search for Philips AC2889 HTTP and follow the configuration steps.

## Requirements

* Home Assistant
* Philips AC2889/10
* The air purifier and Home Assistant must be connected to the same local network
* A stable IP address for the air purifier is recommended

## Communication

The integration communicates directly with the purifier over the local network using HTTP.

No Philips cloud account or cloud service is required for the communication between Home Assistant and the purifier.

## Credits

This project uses code and functionality from:

* [`py-air-control`](https://github.com/rgerganov/py-air-control) by **rgerganov**

Many thanks to the developers and contributors of `py-air-control` for their work on reverse-engineering and controlling Philips air purifiers.

## Disclaimer

This is an unofficial Home Assistant custom integration and is **not affiliated with or endorsed by Philips**.

Use it at your own risk.

## License

See the `LICENSE` file included in this repository.
