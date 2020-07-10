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