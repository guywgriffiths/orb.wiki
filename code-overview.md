## Arduino Basics

The Arduino environment provides two functions setup and loop.

<code>setup()</code> gets called once after reset

<code>loop()</code> gets called repeatedly

```ino

setup() {

}

loop() {

}

```

## Software Features

* LED control
* mDNS responder
* Wifi configuration manager
* Webserver & Http endpoints
* RF433 remote control
* MQTT control

## Initialization

The ESP needs a small amount of hardware configuration when attaching devices to the IO pins. This configuration is performed in the setup() function. 

```ino
#define USB_A_POWER_PIN D7

setup() {
  pinMode( USB_A_POWER_PIN, OUTPUT );
  digitalWrite(USB_A_POWER_PIN, LOW);
}
```
