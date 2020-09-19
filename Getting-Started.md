# Post data to server

## Body Format
```json
{
 "deviceId": "$YOUR_DEVICE_ID",
 "data": {
  "stringKey": "value1",
  "booleanKey": true,
  "numericKey": 34.2
 }
}
```

## HTTP

Make post request to url: `http://ovor.harusnyasihbisa.com/data-lake`

cURL Example
```bash
curl \
 --header 'Content-Type: application/json' \
 --header 'x-access-token: ${YOUR_ACCESS_TOKEN}' \
 --request POST 'http://ovor.harusnyasihbisa.com/data-lake' \
 --data-raw '{"deviceId": "${YOUR_DEVICE_ID}", "data": {"key1":"value1"}}'
```

## Socket.IO

Emit data to event `'create', 'data-lake'`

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