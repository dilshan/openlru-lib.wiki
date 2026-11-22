# Open LRU Fingerprint Library

**openlru-lib** is a small, readable, dependency-free C library for LRU series USB fingerprint sensors on Linux. It talks to the sensor directly over USB and gives applications two things:

* **Probe** - find the sensors that are plugged in.
* **Read** - detect a finger, download the raw fingerprint image, and read the feature template the sensor extracts.

> **Scope:** the library contains no fingerprint matching, searching or verification. Images and templates are only *read* from the sensor.

## Documentation

| Page | Contents |
|---|---|
| [Installation](Installation) | requirements, build, install, udev rule |
| [Quick Start](Quick-Start) | a complete program in 20 lines || [API Reference](API-Reference) | index of every function |
| [Types and Constants](API-Types-and-Constants) | structs, enums, size constants |
| [Probing and Opening](API-Probing-and-Opening) | `olru_probe`, `olru_open`, `olru_close`, `olru_link_check` |
| [Reading Fingerprints](API-Reading-Fingerprints) | capture, image and template functions |
| [Image Export](API-Image-Export) | BMP helpers |
| [Errors and Diagnostics](API-Errors-and-Diagnostics) | status codes, sensor codes |
| [Examples](Examples) | the GTK programs and code recipes |
| [Architecture](Architecture) | source layout and layering |
| [USB Protocol](USB-Protocol) | packet format, commands, transports |
| [Supported Devices](Supported-Devices) | USB ids and models |
| [Troubleshooting](Troubleshooting) | common problems and fixes |