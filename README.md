# Mini Soccer Bot

![](./assets/e704633b-6c8f-4214-96c8-1485858cd5f0a.JPEG)

An RC mini soccer bot

## CAD

Check [final design](./cad/Combined.stl) for combined, print each items in [cad/items](./cad/items)!

Reference final design for building

## Firmware

### Prerequisites (to have)

- PlatformIO extension
- Visual Studio Code

### Steps

Open PlatformIO in [firmware directory](./firmware), let it download as shown below:

![pio loading](./assets/Code_AUguxinO69.png)

Once done, on bottom left click Checkmark icon (Upload)

![upload button pio](./assets/aXr1K8mqHs.png)

## BOM

- 4x JGA25
- A ton of ABS filament for printing [design](#cad)
- AWG18 for wiring
- ESP32 classic
- PS3/PS4 controller
- And a buttload amount of patience (because it's indeed that bad)

## To do

### Important
- Direct connection bot <-> controller

### Misc
* Implement USB HID as host ESP32-S2
	* Debug all controller inputs
* Implement ESP-NOW to bot
	* Automatic channel switching (mitigating crowd), perhaps pairing by sticking TX/RX (?)
	* Encrypt packets, gotta account for power usage tho
