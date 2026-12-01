# LED Lamp dashboard

Web Bluetooth dashboard for a **LEDDMX-03** LED strip controller (the kind controlled by the "LED LAMP" app).

**Open it:** https://ady1999.github.io/Led-Lamp/

## Use
- **iPhone/iPad:** open the link in the **Bluefy** browser (Safari doesn't support Web Bluetooth).
- **Mac/PC:** open it in Chrome or Edge. Windows can connect but can't read this controller's characteristic.
- Close the LED LAMP app first. The controller accepts one connection at a time.
- Tap **Connect** and pick `LEDDMX-03-xxxx`.

## Features
- Power, colour, brightness.
- 210 built-in effects with speed, play/pause and direction.
- Music modes and sensitivity.
- Software animations.
- Segment painter preview with DIY colour-list upload.
- Strip setup (chip type, pixel count, colour order).
- Raw command sender and a TX/RX log.

## Protocol
Commands are 9-byte frames written to service `FFE0`, characteristic `FFE1`. The command values come from the decompiled LED LAMP Android app.
