## XTL5000/2500 O/M-Series Head

The XTL odyssey heads are annoying - the rear aux mic pin is only enabled with a rear PTT, which cannot be emulated via SB9600. Therefore, TX audio has to come through the mic connection on the head itself. Therefore, only the dash mount configuration is supported. To use XTLs in a headless configuration, you must configure the radio as a W9 head.

### Hardware Required

* SB9600 RIB
* Bidirectional Soundcard (Speaker & Mic Connections)

### Connector Pinouts

J2 Accessory Connector (Rear)

<img src="https://user-images.githubusercontent.com/29879554/225781325-78310df2-2436-4497-bb01-c74e0c73d0f9.png" height="256px" />

Mobile Microphone Port (Front)

<img src="https://user-images.githubusercontent.com/29879554/225781167-29a82b2f-6025-4365-bd83-63f8ae930227.png" height="256px" />

### Mic/Speaker Connections

TX Audio - Front MMP (Mobile Mic Port) Connector

| Pin | Description | Soundcard Connection |
| ----------- | ----------- | ----------- |
| 5 | Ground | Ground |
| 7 | Mic Hi | Speaker/Headphones Out |

RX Audio - Rear J2 Connector

| Pin | Description | Soundcard Connection |
| ----------- | ----------- | ----------- |
| 1 | Ground | Ground |
| 21 | RX Filtered Audio | Mic in |

### SB9600 Connections

Rear J2 Connector

| Pin | Description | RIB Connection
| ----------- | ----------- | ----------- |
| 1 | Ground | Ground |
| 2 | BUS+ | BUS+ |
| 3 | BUS- | BUS- |
| 9 | /BUSY (active-low BUSY) | /BUSY |

***
