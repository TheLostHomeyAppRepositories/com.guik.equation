<p align="center">
  <img src="drivers/SIN-4-FP-21/assets/images/large.jpeg" alt="Equation pilot wire module" width="200">
</p>

<h1 align="center">Equation for Homey</h1>

<p align="center">
  Unofficial Homey app that controls the Equation® Zigbee pilot wire heating module (SIN-4-FP-21_EQU).
</p>

<p align="center">
  <img src="assets/images/large.png" alt="Pilot wire module wired behind an electric heater" width="500">
</p>

> This repository is a fork of [armandabric/net.forgebinaire.nodon](https://github.com/armandabric/net.forgebinaire.nodon), adapted to the Equation-branded version of the module.

NodOn® is a French company specialized in radio products for connected housing and connected buildings. Equation® is a Leroy Merlin (Adeo) brand that rebrands NodOn® products. The SIN-4-FP-21_EQU module drives electric heaters through the French pilot wire (*fil pilote*) system and reports their power consumption.

## Features

- **Pilot wire control**: Stop, Comfort, Comfort -1°C, Comfort -2°C, Eco and Frost protection.
- **Energy metering**: instantaneous power (`measure_power`) and cumulated energy (`meter_power`).
- **Flows**
  - Trigger: *The pilot wire mode changed to…*
  - Conditions: *Mode is…*, *Power is greater / less than…* (strict or inclusive)
  - Action: *Set the pilot wire mode to…*
- **Device settings**: power correction factor and startup mode.
- English and French translations.

## Supported device

| Device | Zigbee manufacturer | Product ID |
| --- | --- | --- |
| Zigbee pilot wire heating module with metering | `Adeo` | `SIN-4-FP-21_EQU` |

Datasheet and user guide are available in [`docs/`](docs/).

## Requirements

- A Homey Pro running firmware **12.0.1 or later** (Homey Apps SDK v3, local platform).
- [Node.js](https://nodejs.org/) and npm to install the dependencies and the [Homey CLI](https://apps.developer.homey.app/the-basics/getting-started/homey-cli) (provided as a dev dependency).

## Installation

```bash
git clone https://github.com/guikbsx/com.guik.equation.git
cd com.guik.equation
npm install
```

Log in to your Homey account, then run the app on your Homey:

```bash
npx homey login
npm run dev            # homey app run
```

To install it permanently on your Homey instead:

```bash
npx homey app install
```

## Usage

1. Open the Homey app and add a new device: **Equation › Pilot wire module (SIN-4-FP-21_EQU)**.
2. Put the module in pairing mode as described in the [user guide](docs/SIN-4-FP-21-UG-FR-EN-V5_digital.pdf).
3. Control the heater mode from the device tile, or automate it with the flow cards listed above.

## Development

| Command | Description |
| --- | --- |
| `npm run dev` | Run the app on your Homey (`homey app run`) |
| `npm run lint` | Lint the sources with ESLint |
| `npm run homey:validate` | Validate the app at the `verified` level |
| `npm run homey:build` | Build the app |

`app.json` is generated: edit the files under `.homeycompose/` and `drivers/*/driver.*.compose.json` instead. GitHub Actions workflows validate the app on every push and handle versioning and publishing to the Homey App Store.

## Project structure

```
├── app.mjs                     # App entry point
├── .homeycompose/              # App manifest and custom capabilities (pilot wire mode/state, power)
├── drivers/SIN-4-FP-21/        # Driver, device, custom Zigbee clusters, flows and settings
├── locales/                    # Translations
├── assets/                     # App icon and store images
├── docs/                       # Datasheet, user guide and Zigbee interview of the module
├── README.txt, README.fr.txt   # Homey App Store descriptions
└── .github/workflows/          # Validate, version and publish workflows
```

## Credits

- Forked from the NodOn Homey app [net.forgebinaire.nodon](https://homey.app/fr-ma/app/net.forgebinaire.nodon/NodOn/) ([source](https://github.com/armandabric/net.forgebinaire.nodon)).
- It reuses the work done by @Koenkk in [zigbee-herdsman-converters](https://github.com/Koenkk/zigbee-herdsman-converters/commit/6c75e42ac377957f5ca660697c16daa541a7ecb4#diff-8eafbf4cba1fded17140fc136aa170cf7fd0cbf95735e78e49c0e7c1465033bfR27), adapted to Homey.
- Also based on the work of @zigbeefordomoticz: [Domoticz-Zigbee](https://github.com/zigbeefordomoticz/Domoticz-Zigbee/blob/8694b20295687d1bcaffe00a8d48e50449e04446/Modules/adeo.py).
- Device references: [Blakadder Zigbee database](https://zigbee.blakadder.com/NodOn_SIN-4-FP-21.html), [Zigbee2MQTT](https://www.zigbee2mqtt.io/devices/SIN-4-FP-21.html).

Issues and suggestions: [GitHub issues](https://github.com/guikbsx/com.guik.equation/issues).
