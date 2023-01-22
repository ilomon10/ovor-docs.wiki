# Protocol Connection
You can connect your device through this 3 protocol:

## HTTP
Send on this path: `user/:username/device/:device_id` required device key on header `x-device-key` with this following body:
```json
{
  "field1": "value",
  "field2": "value"
}
```

## Websocket

## MQTT

