# FauxmoESP

Amazon Alexa support for ESP8266, ESP32 and Raspberry Pi Pico W devices.

This is a library for ESP8266/ESP32-based/Raspberry Pi Pico W devices that emulates Philips Hue lights and thus allows you to control them using this protocol, in particular from Alexa-powered devices like the Amazon Echo or the Dot.

[![license](https://img.shields.io/badge/license-MIT-orange.svg)](LICENSE)

## Feel like donating a bit to help fund buying real Hue devices to assist development? 
[![donate](https://img.shields.io/badge/donate-PayPal-blue.svg)](https://www.paypal.com/paypalme/pjvint)

## Discussions on Github
We now have a place for general discussion, ideas, projects etc. - https://github.com/vintlabs/fauxmoESP/discussions

## Notice

**As of October 2020 https://github.com/vintlabs/fauxmoESP is the new home for fauxmoESP!!**

**Many thanks for all of the work that Xose Perez has put into this project!**


## History

2020-12-22 Version 3.2 released. Devices now show properly in the Alexa App as a bulb.

2020-12-08 Version 3.1.2 released. New version available in Arduino Library Manager or at https://github.com/vintlabs/fauxmoESP/releases/tag/3.1.2  PlatformIO is still pending update.

Before version 3.0.0, the library used a different protocol (emulating Belkin Wemo devices). The library was a port of Maker Musings' [Fauxmo Python library][6] to the ESP8266 platform. Support for ESP32 and Gen2 devices was added by Frank Hellmann <frank at vfx dot to> and Bibi Blocksberg respectively.

Since version 3.0.0 the library uses a different approach and emulates Philips Hue lights instead. This allows for a simpler code and also support for numeric values (you can now say "Alexa, set light to 50"). This version has been inspired by the [node-red-contrib-alexa-local](https://github.com/originallyus/node-red-contrib-alexa-local) plugin for NodeRED and the [ESPalexa](https://github.com/Aircoookie/Espalexa) library by Christian Schwinne.

## Dependencies

Besides the libraries already included with the Arduino Core for ESP8266 or ESP32, these libraries are also required to use fauxmoESP:

ESP8266:

* [ESPAsyncTCP][3] 2.0.0 or later, from [ESP32Async][5]. Its repository was archived in January 2025, but 2.0.0 is still the version to use on ESP8266.

ESP32:

* [AsyncTCP][4] 3.3.5 or later, from [ESP32Async][5]

Raspberry Pi Pico

* This library uses [AsyncTCP_RP2040W][8] library by [khoih-prog][9]

### PlatformIO

If you are using PlatformIO (check the section bellow on how to compile it) the required libraries should be installed automatically.

### Arduino IDE

You will need to install the required library from sources. Your best option is to download the library as a ZIP file and install it using the option under "Sketch > Include Library > Add .ZIP Library...".

You can look for it manually but I have gathered the URL here for convenience:

|Device|Library|Repository|ZIP|
|-|-|-|-|
|ESP8266|**ESPAsyncTCP** by ESP32Async|[GIT](https://github.com/ESP32Async/ESPAsyncTCP)|[ZIP](https://github.com/ESP32Async/ESPAsyncTCP/archive/refs/heads/main.zip)|
|ESP32|**AsyncTCP** by ESP32Async|[GIT](https://github.com/ESP32Async/AsyncTCP)|[ZIP](https://github.com/ESP32Async/AsyncTCP/archive/refs/heads/main.zip)|
|Raspberry Pi Pico W|**AsyncTCP_RP2040W** by Khoi Hoang |[GIT](https://github.com/khoih-prog/AsyncTCP_RP2040W)|[ZIP](https://github.com/khoih-prog/AsyncTCP_RP2040W/archive/master.zip)|

## Usage

The library is very easy to use, basically instantiate an object, connect to the Wifi, add one or more virtual devices and bind the callback to get the messages. An schematic example could be:

```
#include <fauxmoESP.h>

fauxmoESP fauxmo;

void setup() {

    Serial.begin(115200);

    ... connect to wifi ...

    fauxmo.addDevice("light one");
    fauxmo.addDevice("light two");
    fauxmo.addDevice("light three");
    fauxmo.addDevice("light four");

    fauxmo.setPort(80); // required for gen3 devices
    fauxmo.enable(true);

    fauxmo.onSetState([](unsigned char device_id, const char * device_name, bool state, unsigned char value) {
        Serial.printf("[MAIN] Device #%d (%s) state: %s value: %d\n", device_id, device_name, state ? "ON" : "OFF", value);
    });

}

void loop() {
    fauxmo.handle();
}

```

(Check the examples folder)

### What onSetState receives

`state` is on or off, and `value` is the brightness, on the Hue scale Alexa uses: 1 (dimmest) to 254 (full).

- Alexa converts a percentage by multiplying by 2.54 and rounding up: "30 percent" arrives as 77, 100% as 254.
- "Turn off" sets `state` to false and leaves `value` at the last brightness. Off is not brightness 0.
- A "turn on" request without a brightness keeps the last brightness; a device that has never had one gets 255. Alexa may follow it with a brightness of its own: in tests, both an Echo and an Echo Dot sent 254 straight after turning on a new device, so `onSetState` can be called twice.

`setState()` accepts any value from 0 to 255; fauxmoESP reports it to Alexa within 1–254.

### When a device changes outside Alexa

If a device can change state without Alexa (a physical button, MQTT, a timer...), give fauxmoESP the new state so it reports it the next time Alexa asks. Either:

- **push** it with `fauxmo.setState(device_id_or_name, state, value)` whenever it changes, or
- **pull** it with `onGetState`, which is called each time Alexa asks for one device's state, just before the reply is sent:

```cpp
fauxmo.onGetState([](unsigned char device_id, const char * device_name, bool & state, unsigned char & value) {
    state = digitalRead(RELAY_PIN);
    value = state ? 255 : 0;
});
```

What the callback sets is stored, as with `setState()`. Like `onSetState`, it should return quickly (see Troubleshooting).

Neither way notifies Alexa by itself: fauxmoESP only answers when Alexa asks, so the Alexa app shows the change on its next query.

## To use with ESP-IDF

Add `#include "Arduino.h"`


Then run the "discover devices" option from your Alexa app or web (in the Smart Home section). A new device with the name you have configured should appear. Tell Alexa to switch it on or off and check your terminal ;)

## Troubleshooting

Current status of the library:

|Platform|Gen1|Gen2|Gen3|
|---|---|---|---|
|ESP8266 Core 2.3.X|OK|OK?|OK (1)|
|ESP8266 Core 2.4.0|OK (2)|OK? (2)|OK (1, 2)|
|ESP8266 Core 2.4.1|OK (2)|OK? (2)|OK (1, 2)|
|ESP8266 Core 2.4.2|OK (2)|OK? (2)|OK (1, 2)|
|ESP32|OK|OK?|OK (1)|
|Raspberry Pi Pico W Core 2.6.0|OK|OK|OK (1)|

(1) When using gen3 devices TCP port must be 80 always.
(2) Arduino Core for ESP8266 2.4.x requires LwIP set to "v1.4 Higher Bandwidth". For current cores, see the lwIP note below.

* fauxmoESP 3.1.X: When using with gen3 devices TCP port must be 80. You can define it with the `setPort` method.

* fauxmoESP 3.1.X: If you application already uses port 80 you can prevent fauxmoESP from creating its own webserver and inject the values from your application handlers to the library. Check the fauxmoESP_External_Server example. With ESPAsyncWebServer, use the `process()` overload that returns the reply (`code`, `contentType`, `content`) and send it with `request->send()`, as the example does. The other `process()` writes straight to the connection, and ESPAsyncWebServer 3.x then sends a second response of its own after it.

* ESP8266: build with the lwIP variant set to "v2 Higher Bandwidth": Tools > lwIP Variant in the Arduino IDE, or the `-DPIO_FRAMEWORK_ARDUINO_LWIP2_HIGHER_BANDWIDTH` build flag in PlatformIO (as in the examples). The default, "v2 Lower Memory", uses 536-byte TCP segments; some people have had discovery fail with it and others haven't (see [#236](https://github.com/vintlabs/fauxmoESP/issues/236) and [#227](https://github.com/vintlabs/fauxmoESP/issues/227)). Cores 3.0 and later only have lwIP v2. The old advice for core 2.4.x was "v1.4 Higher Bandwidth" (`-DPIO_FRAMEWORK_ARDUINO_LWIP_HIGHER_BANDWIDTH`); current PlatformIO versions ignore that flag.

* The `onSetState` and `onGetState` callbacks are called from inside the network code (the AsyncTCP task on ESP32), so they should return as fast as possible: no `delay()` or network calls. In `onSetState`, rather than doing the work there, save the data (device_id and state, for instance) and process it from your main loop.

* Some people have reported problems when the ESP and the Alexa devices are connected to different wireless networks (like 2.4 and 5GHz bands on some routers). See https://bitbucket.org/xoseperez/fauxmoesp/issues/53.

* `fauxmo.enable(true)` returns `false` if it couldn't start everything, and with debug output on it says what failed. Usually another library already uses the TCP port (for example a web server on port 80) or, on ESP8266, UDP port 1900 (for example an SSDP library). Without the TCP server Alexa can't control the devices, and without UDP 1900 it can't discover them.

* PlatformIO: if a build tries to compile libraries meant for another platform (for example AsyncTCP in an ESP8266 build), add `lib_compat_mode = strict` to your platformio.ini, so that only libraries compatible with the platform and framework are used.

[1]:https://github.com/esp8266/Arduino
[2]:http://docs.platformio.org/en/stable/platforms/espressif8266.html#using-arduino-framework-with-staging-version
[3]:https://github.com/ESP32Async/ESPAsyncTCP
[4]:https://github.com/ESP32Async/AsyncTCP
[5]:https://github.com/ESP32Async
[6]:https://github.com/makermusings/fauxmo
[7]:https://github.com/earlephilhower/arduino-pico
[8]:https://github.com/khoih-prog/AsyncTCP_RP2040W
[9]:https://github.com/khoih-prog

## If you enjoy this, please consider supporting us by purchasing a module from us!
http://www.vintlabs.com

## License

Copyright (C) 2016-2020 by Xose Pérez <xose dot perez at gmail dot com>, 2020 by Paul Vint <pjvint at gmail dot com>

The MIT License (MIT)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
