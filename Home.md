# Open LRU Fingerprint Library

**openlru-lib** is a small, readable, dependency-free C library for LRU series USB fingerprint sensors on Linux. It talks to the sensor directly over USB and gives applications two things:

* **Probe** - find the sensors that are plugged in.
* **Read** - detect a finger, download the raw fingerprint image, and read the feature template the sensor extracts.

> **Scope:** the library contains no fingerprint matching, searching or verification. Images and templates are only *read* from the sensor.

