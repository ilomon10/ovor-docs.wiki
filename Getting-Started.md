# GSM Module

Read basic usage SIM800l [here](https://lastminuteengineers.com/sim800l-gsm-module-arduino-tutorial/)

In this example we use Arduino Nano and SIM800l for communication. Thanks to [vshymanskyy](https://github.com/vshymanskyy/TinyGSM) for TinyGSM library that can be controll many GSM modems, use AT Commands.

Write initial code setup:

```cpp
#include <Arduino.h>
#include <SoftwareSerial.h>

SoftwareSerial SIM(5,6);

#define TINY_GSM_USE_GPRS true

const char apn[]        = "YourAPN";
const char gprsUser[]   = "";
const char gprsPass[]   = "";

const char server[]     = "vsh.pp.ua";
const char resource[]   = "/TinyGSM/logo.txt";
const char port         = 443;

#include <TinyGsmClient.h>
#include <ArduinoHttpClient.h>

TinyGsm        modem(SIM);

TinyGsmClient client(modem);
HttpClient    http(client, server, port);

void setup() {
  SERIALMON.begin(9600);
  delay(10);
  
  SIM.begin(19200);
  delay(6000);

  SERIALMON.println("Initializing modem...");
  modem.init();
}

void loop() {

  if (!modem.isNetworkConnected()) {
    SERIALMON.print("Waiting for network...");
    if (!modem.waitForNetwork()) {
      SERIALMON.println("fail");
      delay(10000);
      return true;
    }
    SERIALMON.println("success");
  }

  if (!modem.isGprsConnected()) {
    SERIALMON.print(F("Connecting to "));
    SERIALMON.print(apn);
    if (!modem.gprsConnect(apn, gprsUser, gprsPass)) {
      SERIALMON.println(" fail");
      delay(10000);
      return true;
    }
    SERIALMON.println(" success");
    IPAddress local = modem.localIP();
    SERIALMON.print("Local IP:");
    SERIALMON.println(local);
  }

}

```

Change url to `ovor.maesalab.net` with path `/data-lake`

```diff
- const char server[]     = "vsh.pp.ua";
- const char resource[]   = "/TinyGSM/logo.txt";
- const char port         = 443;
+ const char server[]     = "ovor.maesalab.net";
+ const char resource[]   = "/data-lake";
+ const char port         = 80;
```

then add your device key to parameter `x-device-key`, you can get from device page.

```diff
+ const char server[]     = "ovor.maesalab.net";
- const char resource[]   = "/data-lake";
+ const char resource[]   = "/data-lake?x-device-key=$YOUR_DEVICE_KEY";
+ const char port         = 80;
```

Now we setup http post request
```cpp
void loop() {
  // Connect to network
  if (!modem.isNetworkConnected()) {
    SERIALMON.print("Waiting for network...");
    if (!modem.waitForNetwork()) {
      SERIALMON.println("fail");
      delay(10000);
      return;
    }
    SERIALMON.println("success");
  }

  // Activate GPRS
  if (!modem.isGprsConnected()) {
    SERIALMON.print(F("Connecting to "));
    SERIALMON.print(apn);
    if (!modem.gprsConnect(apn, gprsUser, gprsPass)) {
      SERIALMON.println(" fail");
      delay(10000);
      return;
    }
    SERIALMON.println(" success");
    IPAddress local = modem.localIP();
    SERIALMON.print("Local IP:");
    SERIALMON.println(local);
  }

  // Send data
  int err = http.post(resource, "application/json", data);
  if(err != 0) {
    SERIALMON.println(F("failed to connect"));
    delay(10000);
    return;
  }

  int status = http.responseStatusCode();
  SERIALMON.print(F("Response status code: "));
  SERIALMON.println(status);
}
```

data format to be post

```json
{
  "data": {
    "$FIELD_1": "$VALUE",
    "$FIELD_2": "$VALUE",
    "$FIELD_n": "$VALUE"
  }
}
```

```diff
...

    SERIALMON.println(" success");
    IPAddress local = modem.localIP();
    SERIALMON.print("Local IP:");
    SERIALMON.println(local);
  }

  // Send data
+  String data = "{ \"data\": { \"current\": 0.3, \"voltage\": 12 }";
  // OR
+  String  data = "{";
+          data +=   "\"data\": {";
+          data +=     "\"current\":"; data += 0.3; data += ",";
+          data +=     "\"voltage\":"; data += 12;
+          data +=   "}";
+          data += "}";
  
  int err = http.post(resource, "application/json", data);
  if(err != 0) {
    SERIALMON.println(F("failed to connect"));
    delay(10000);
    return;
  }

...
```

Final code:

```cpp
#include <Arduino.h>
#include <SoftwareSerial.h>

SoftwareSerial SIM(5,6);

#define TINY_GSM_USE_GPRS true

const char apn[]        = "YourAPN";
const char gprsUser[]   = "";
const char gprsPass[]   = "";

const char server[]     = "ovor.maesalab.net";
const char resource[]   = "data-lake?x-device-key=$YOUR_DEVICE_KEY";
const char port         = 80;

#include <TinyGsmClient.h>
#include <ArduinoHttpClient.h>

TinyGsm         modem(SIM);

TinyGsmClient   client(modem);
HttpClient      http(client, server, port);

void setup() {
  SERIALMON.begin(9600);
  delay(10);
  
  SIM.begin(19200);
  delay(6000);

  SERIALMON.println("Initializing modem...");
  modem.init();
}

void loop() {

  if (!modem.isNetworkConnected()) {
    SERIALMON.print("Waiting for network...");
    if (!modem.waitForNetwork()) {
      SERIALMON.println("fail");
      delay(10000);
      return true;
    }
    SERIALMON.println("success");
  }

  if (!modem.isGprsConnected()) {
    SERIALMON.print(F("Connecting to "));
    SERIALMON.print(apn);
    if (!modem.gprsConnect(apn, gprsUser, gprsPass)) {
      SERIALMON.println(" fail");
      delay(10000);
      return true;
    }
    SERIALMON.println(" success");
    IPAddress local = modem.localIP();
    SERIALMON.print("Local IP:");
    SERIALMON.println(local);
  }
  
  String  data = "{";
          data +=   "\"data\": {";
          data +=     "\"current\":"; data += 0.3; data += ",";
          data +=     "\"voltage\":"; data += 12;
          data +=   "}";
          data += "}";

  int err = http.post(resource, "application/json", data);
  if(err != 0) {
    SERIALMON.println(F("failed to connect"));
    delay(10000);
    return;
  }

  int status = http.responseStatusCode();
  SERIALMON.print(F("Response status code: "));
  SERIALMON.println(status);

}
```

# Example

## Ethernet Shield

Write initial code:

```cpp
#include <Ethernet.h>
#include <EthernetClient.h>

EthernetClient client;

uint8_t pinSensor = A0;
long value = 0;

byte mac[] = {
  0xDE, 0xAD, 0xBE, 0xEF, 0xFE, 0xED
};

void setup() {
  pinMode(pinSensor, INPUT);
  Serial.begin(9600);
  while (!Serial) {
    ; // wait for serial port to connect. Needed for native USB port only
  }
  Serial.println("Initialize Ethernet with DHCP:");
  while(Ethernet.begin(mac) == 0) {
    ;
  }
  Serial.print("  DHCP assigned IP ");
  Serial.println(Ethernet.localIP());
  delay(2000);
}

void loop() {
  long raw = analogRead(pinSensor);
  value = (raw * 100) / 1024;
}

```

Setup http request:

```cpp
#include <Ethernet.h>
#include <EthernetClient.h>
#include <ArduinoHttpClient.h>

EthernetClient client;

uint8_t pinSensor = A0;
long value = 0;

byte mac[] = {
  0xDE, 0xAD, 0xBE, 0xEF, 0xFE, 0xED
};

const char hostname[] = "ovor.maesalab.net";
const char path[] = "/data-lake?x-device-key=$YOUT_DEVICE_KEY";

HttpClient http(client, hostname);

Timer<5> timer;

void setup() {
  pinMode(pinSensor, INPUT);
  Serial.begin(9600);
  while (!Serial) {
    ; // wait for serial port to connect. Needed for native USB port only
  }
  Serial.println("Initialize Ethernet with DHCP:");
  while(Ethernet.begin(mac) == 0) {
    ;
  }
  Serial.print("  DHCP assigned IP ");
  Serial.println(Ethernet.localIP());
  delay(2000);
  timer.every((1000L * 30L), httpRequest);
  timer.every(1000L, collectData);
}

void loop() {
  long raw = analogRead(pinSensor);
  value = (raw * 100) / 1024;
  
  int err = 0;

  String data = "{ \"data\": {\"intensitas_hujan\":";
          data += value;
          data += "} }";

  Serial.println(data);
  
  err = http.post(path,  "application/json", data);
  if(err == 0) {
    Serial.println("Request OK");
    err = http.responseStatusCode();
    if(err >= 0) {
      Serial.print("Got status code");
      Serial.println(err);
    } else {    
      Serial.print("Getting response failed: ");
      Serial.println(err);
    }
  } else {
    Serial.print("Connect failed: ");
    Serial.println(err);
  }
  http.stop();
  return true;
}

```

# Authentication

## HTTP

Include secret key to header when make a request. [read](#http-1)

## Socket.IO

Make this request after socket is connected

```js
socket.emit('create', 'authentication', {
  "strategy": "deviceKey",
  "data": "$YOUR_DEVICE_KEY"
});
```

# Post data to server

## Body Format
```json
{
 "deviceId": "$YOUR_DEVICE_ID",
 "data": {
  "timestamp": 1605018763,
  "stringKey": "value1",
  "booleanKey": true,
  "numericKey": 34.2
 }
}
```

## Response
```json
{
 "_id": "DATA_ID",
 "deviceId": "$YOUR_DEVICE_ID",
 "data": {
  "timestamp": 1605018763,
  "stringKey": "value1",
  "booleanKey": true,
  "numericKey": 34.2
 },
 "created_at": "TIME_IN_ISO_FORMAT",
 "updated_at": "2020-11-10T14:35:16.395Z"
}
```

## HTTP

Make post request to url: `http://ovor.harusnyasihbisa.com/data-lake`

cURL Example
```bash
curl \
 --header 'Content-Type: application/json' \
 --header 'x-device-key: ${YOUR_DEVICE_KEY}' \

 # or use access token
 # --header 'x-access-token: ${YOUR_ACCESS_TOKEN}' \

 --request POST 'http://ovor.harusnyasihbisa.com/data-lake' \
 --data-raw '{"deviceId": "${YOUR_DEVICE_ID}", "data": {"key1":"value1"}}'
```

## Socket.IO

Emit data to event `'create', 'data-lake'`. You need to [authenticate](#authentication) before make this request.

Example
```js
socket.emit('create', 'data-lake', {
  "deviceId": "$YOUR_DEVICE_ID",
  "data": {
    "key1": "value1"
  }
});
```

## WebSocket

You must know to connect websocket to socket.io directly. [this is a basic solution](https://stackoverflow.com/questions/29604563/websocket-client-to-socket-io) and you can send message to event `'create', 'data-lake'`.

Example
```js
ws.send('42' + JSON.stringify(['create', 'data-lake', {
  "deviceId": "$YOUR_DEVICE_ID",
  "data": {
    "key1": "value1"
  }
}]));
```
> **Note:** Read engine.io docs.


## MQTT

> **Note:** This protocol is under development. You cannot access it now.


`mqtt://ovor.harusnyasihbisa.com/data-lake`

```json
[
 "create",
 {
  "deviceId": "${YOUR_DEVICE_ID}",
  "data": {
   "key1": "value1"
  }
 }
]
```

> **Note:** Authenticate when you connected to broker

## Microcontroller

> **Node:** Example on Arduino framework

### ESP8266

Use latest [arduinoWebsocket](https://github.com/Links2004/arduinoWebSockets) library for websocket connection and [ArduinoJSON](https://github.com/bblanchon/ArduinoJson) to easy build json data.

Example to make [socketio emit](#socketio-1) format with json

```cpp
// Please read https://github.com/Links2004/arduinoWebSockets/blob/master/examples/esp8266/WebSocketClientSocketIO/WebSocketClientSocketIO.ino

// create JSON message for Socket.IO (event)
DynamicJsonDocument doc(1024);
JsonArray array = doc.to<JsonArray>();
        
// add evnet name
// Hint: socket.on('create', 'data-lake',....
array.add("create");
array.add("data-lake");

// add payload (parameters) for the event
JsonObject param1 = array.createNestedObject();
param1["deviceId"] = "$YOUR_DEVICE_ID";

JsonObject data = param1.createNestedObject("data");
data["stringKey"] = "value1";
data["booleanKey"] = true;
data["numberKey"] = 34.2;

// JSON to String (serializion)
String output;
serializeJson(doc, output);

// Send event        
socketIO.sendEVENT(output);
```