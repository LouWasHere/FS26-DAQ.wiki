# FS26-DAQ Wiki

FS26-DAQ is a dual-core telemetry data-acquisition system for the FS26 Leeds Gryphons platform.
The current firmware combines GPS positioning, CAN telemetry from the ECU, and LoRa broadcast on the LR1121 radio.
For information about the receiver that picks up the data this system emits, please see the RCV repository wiki [here](https://github.com/LouWasHere/FS26-RCV/wiki/Home).

## Wiki Map

- [System Architecture](Architecture)
- [Telemetry Flow](Telemetry-Flow)
- [Hardware Construction](Hardware-Construction)
- [Build and Deploy](Build-and-Deploy)
- [Screen Programming Quick Start](Screen-Programming-Quick-Start)
- [Possible FS27 improvements](Possible-Improvements)

## What the firmware does

- Core 0 handles GPS UART processing and CAN reception.
- Core 1 handles LoRa transmission.
- GPS data is parsed from NMEA sentences, filtered, and shared safely across cores.
- CAN data is collected from the ECU stream and merged into the transmitted telemetry.

## Where to start in the code

- [`FS26-DAQ.c`](../blob/main/FS26-DAQ.c) contains the main dual-core control flow.
- [`gps.c`](../blob/main/gps.c) implements GPS setup, parsing, and filtering.
- [`can_handler.c`](../blob/main/can_handler.c) handles MCP2515 reception and sensor extraction.
- [`lr1121_tx.c`](../blob/main/lr1121_tx.c) implements LR1121 TX-only operation.
- [`FS26_Ryland`](https://github.com/LouWasHere/FS26-DAQ/tree/main/FS26_Ryland) folder contains the WinStar SmartDisplay builder files.

## Additional Sofware

- MoTeC M84 Software can be found [here](https://moteconline.motec.com.au/ResourceDownload/DownloadPayload?ResourceTypeName=Software&ResourceName=M84ECUManagerRelease&Version=01.20.00.A2).
- FuelTech FT550LITE Software can be found [here](https://files.fueltech.net/software/ftmanager.zip).
- WinStar SmartDisplay GUI builder is a bit trickier - you need to fill in the form [here](https://www.winstar.com.tw/GUIBuilder/sign.html) and download from the provided link. Then, you can open the existing project or make a new one (for our display select 3.5" GPIO display with Custom CAN).

