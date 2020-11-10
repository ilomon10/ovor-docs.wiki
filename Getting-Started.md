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