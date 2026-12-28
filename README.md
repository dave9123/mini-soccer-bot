# Mini Soccer Bot

![](./assets/e704633b-6c8f-4214-96c8-1485858cd5f0a.JPEG)

An RC mini soccer bot

## CAD

Check [final design](./cad/Combined.stl) for combined, print each items in [cad/items](./cad/items)!

Reference final design for building

## Wiring

| Driver | RPWM | LPWM | R_IS | L_IS |
|---|---:|---:|---:|---:|
| BTS 1 left | 18 | 5 | 26 | 25 |
| BTS 2 right | 27 | 32 | 23 | 19 |

![wiring diagram](./assets/firefox_VNnHkWsi7j.jpg)

## Firmware

### Prerequisites (to have)

- PlatformIO extension
- Visual Studio Code

### Steps

After cloning repo, pull Git submodule for firmware repo:

```bash
git submodule update --init --recursive
```

Open PlatformIO in [firmware directory](./firmware), let it download as shown below:

![pio loading](./assets/Code_AUguxinO69.png)

Once done, on bottom left click Checkmark icon (Upload)

![upload button pio](./assets/aXr1K8mqHs.png)

## BOM

| Item               | Amount          |
| ------------------ | --------------- |
| JGA25 motor        | 4               |
| ABS filament       | ~1kg            |
| AWG18              | Red & White ~1m |
| ESP32 Classic      | 1               |
| PS3/PS4 controller | 1               |
| BTS9760B           | 2               |
| _and patience_     | inf (trust)     |

## To do

### Important
- Direct connection bot <-> controller

### Misc
* Implement USB HID as host ESP32-S2
	* Debug all controller inputs
* Implement ESP-NOW to bot
	* Automatic channel switching (mitigating crowd), perhaps pairing by sticking TX/RX (?)
	* Encrypt packets, gotta account for power usage tho
