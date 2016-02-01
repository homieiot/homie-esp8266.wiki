To use Homie for ESP8266, you will need:

* An ESP8266
* The Arduino IDE for ESP8266 (version 2.1.0 minimum)
* Basic knowledge of the Arduino environment (upload a sketch, import libraries, ...)
* Understand [the Homie convention](https://git.io/homieiot)

## Installing Homie for ESP8266

1. Download the [latest version](https://github.com/marvinroger/homie-esp8266/archive/master.zip)
2. Load the `.zip` with **Sketch → Include Library → Add .ZIP Library**

## Bare minimum sketch

```c++
#include <Homie.h>

void setup() {
  Homie.setup();
}

void loop() {
  Homie.loop();
}
```

This is the bare minimum needed for Homie for ESP8266 to work correctly.
If you upload this sketch, you will notice the LED of the ESP8266 will light on ![LED solid](http://i.imgur.com/GTvun79.gif). This is because you are in `configuration` mode.

Homie for ESP8266 has 3 modes of operation:

1. The `configuration` mode is the initial one. It spawns an AP and an HTTP webserver exposing a JSON API. To interact with it, you have to connect to the AP. Then, an HTTP client can get the list of available Wi-Fi networks, and send the credentials (like the Wi-Fi SSID, the Wi-Fi password, ...). Once the device receives the credentials, it boots into `normal` mode.

2. The `normal` mode is the mode the device will be most of the time. It connects to the Wi-Fi, to the MQTT, it sends initial informations to the Homie server (like the local IP, the version of the firmware currently running, ...) and it subscribes from the MQTT to properties change. The device can return to `configuration` mode in different ways (press of a button or custom function).

3. The `OTA` mode is triggered from the `normal` mode when the MQTT server sends a version different from the current firmware version. It will reach the OTA HTTP server and flash the latest firmware available. When it ends (either a success or a failure), it returns to `normal` mode.

## Connecting to the AP and configuring the device

Homie for ESP8266 has spawned a secure AP named `Homie-xxxxxxxx`. For example, if the AP is named `Homie-c631f278`, the AP password is `c631f278`. Connect to it.

Once connected, the webserver is available at `http://homie.config`. To bypass the DNS resolution, you can reach directly `192.168.1.1`. You can then configure the device using the [Configuration JSON API](#todo). When the device receives its configuration, it will reboot to `normal` mode.

## Understanding what happens in `normal` mode

### Visual codes

When the device boots in `normal` mode, it will start blinking:

* Slowly (![Wi-Fi LED blinking](http://i.imgur.com/wqmXYL8.gif)) when connecting to the Wi-Fi
* Faster (![MQTT LED blinking](http://i.imgur.com/OT8a0yu.gif)) when connecting to the MQTT broker

This way, you can have a quick feedback on what's going on. If both connections are established, the LED will stay off. Note the device will also blink during the automatic reconnection, if the connection to the Wi-Fi or the MQTT broker is lost.

### Under the hood

Although the sketch looks like it does not do anything, it actually does quite a lot:

* It automatically connects to the Wi-Fi and MQTT broker. No more network boilerplate code
* It exposes the Homie device on MQTT (as devices / `Device ID`, e.g. `devices/c631f278`)
* It subscribes to the special device property `$ota`, automatically rebooting in OTA mode if OTA is available
* It checks for a button press on the ESP8266, to return to `configuration` mode

## Creating an useful sketch

Now that we understand how Homie for ESP8266 works, let's create an useful sketch. We want to create a smart light.

```c++
#include <Homie.h>

const int PIN_RELAY = D1;

HomieNode light("light", "light");

bool lightOnHandler(String message) {
  if (message == "true") {
    digitalWrite(PIN_RELAY, HIGH);
    Homie.setNodeProperty(light, "on", "true"); // Update the state of the light
    Serial.println("Light is on");
  } else if (message == "false") {
    digitalWrite(PIN_RELAY, LOW);
    Homie.setNodeProperty(light, "on", "false");
    Serial.println("Light is off");
  } else {
    return false;
  }

  return true;
}

void setup() {
  pinMode(PIN_RELAY, OUTPUT);
  digitalWrite(PIN_RELAY, LOW);
  Homie.setFirmware("awesome-light" ,"1.0.0");
  light.subscribe("on", lightOnHandler);
  Homie.registerNode(light);
  Homie.setup();
}

void loop() {
  Homie.loop();
}
```

Alright, step by step:

1. We create a node with an ID of `light` and a type of `light` with `HomieNode light("light", "light");`
2. We set the name and the version of the firmware with `Homie.setFirmware("awesome-light" ,"1.0.0");`
3. We want our `light` node to subscribe to the `on` property. We do that with `light.subscribe("on", lightOnHandler);`. The `lightOnHandler` function will be called when the value of this property is changed
4. We tell Homie for ESP8266 to expose our `light` node by registering it. We do this with `Homie.registerNode(light);`
5. In the `lightOnHandler` function, we want to update the state of the `light` node. We do this with `Homie.setNodeProperty(light, "on", "true");`

In about thirty SLOC, we have achieved to create a smart light, without any hard-coded credentials, with automatic reconnection in case of network failure, and with OTA support. Not bad, right?