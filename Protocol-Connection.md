# Protocol Connection
You can connect your device through this 3 protocol:

## HTTP
Send on this path: `user/:username/device/:device_id`, that required device key on header `x-device-key` with this following body:
```json
{
  "field1": "value",
  "field2": "value"
}
```

Example with cURL
```curl
curl --location --request POST 'http://ovor.com/user/<USER>/device/<DEVICE-ID>' \
--header 'x-device-key: <DEVICE-KEY>' \
--header 'Content-Type: application/json' \
--data-raw '{
  "field1": "some value",
  "field2": 12345
}'
```

## Websocket

## MQTT

