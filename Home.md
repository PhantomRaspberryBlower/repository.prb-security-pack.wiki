# Security Pack Wiki 
## Phantom Raspberry Blower

* hello-world
* gps-locator
* dashcam
* snapshot
* sms-receiver
* credit

This repository contains various security related addons for use with a Raspberry Pi running Kodi. The Raspberry Pi needs to be fitted with the following devices; camera, motion detector, usb modem and GPS.

### gps-locator
Addon for communicating with an Adafruit Ultimate GPS device. Polls the device for current date & time, latitude, longitude, altitude, speed and heading. You can vary how often and for how long to log the details.

### dashcam
Addon for recording videos using Raspberry Pi Camera (PiCamera). Triggered by an external switch to start and stop recording to an external USB hard drive.

### snapshot
Addon for taking snapshots using Raspberry Pi Camera (PiCamera). Triggered by an sms message receieved from the sms-receiver addon.

### sms-receiver
Addon for responding to sms requests.

### credit
Addon that sends an sms message when the phone credit falls below a threshold.