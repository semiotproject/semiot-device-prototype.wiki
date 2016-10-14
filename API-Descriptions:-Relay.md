Below bodies of responses to requests to the given URLs are presented, including the `.well-known/core` URL.

# API Documentation

## Response to GET `http://external/doc`

```
{
  "@context": [
    "https://w3id.org/semiot/device/commoncontext#",
    { "doc": "http://external/doc#" }
  ],
  "@id": "doc:ApiDocumentation",
  "@type": "ApiDocumentation",
  "supportedClass": [
    {
      "@id": "doc:RelayDevice",
      "subClassOf": "Device",
      "supportedProperty": [{
        "property": "location",
        "writable": "true",
        "label": { "@value": "Location", "@language": "en" }
      },
      {
        "property": "label",
        "writable": "false",
        "label": { "@value": "Label", "@language": "en" }
      }],
      "supportedOperation": {
        "method": "PUT",
        "expects": "doc:RelayDevice",
        "returns": "doc:RelayDevice"
      }
    },
    {
      "@id": "doc:relayAction",
      "@type": "Link",
      "range": "ControlAction",
      "supportedOperation": [{
        "method": "GET",
        "returns": "ControlAction"
      },
      {
        "method": "POST",
        "expects": "doc:TurnOnAction"
      },
      {
        "method": "POST",
        "expects": "doc:TurnOffAction"
      }]
    },
    {
      "@id": "doc:TurnOnAction",
      "subClassOf": "ControlAction",
      "label": { "@value": "Turn on", "@language": "en" },
    },
    {
      "@id": "doc:TurnOffAction",
      "subClassOf": "ControlAction",
      "label": { "@value": "Turn off", "@language": "en" }
    },
    {
      "@id": "doc:RelayConfiguration",
      "subClassOf": "DeviceConfiguration",
      "supportedProperty": [
        {
          "label": "Wi-Fi Name",
          "property": "doc:wifiName",
          "valueRequired": true,
          "writable": true
        },
        {
          "label": "Wi-Fi Password",
          "property": "doc:wifiPassword",
          "valueRequired": true,
          "writable": true
        },
        {
          "label": "Auth username",
          "property": "doc:username",
          "valueRequired": true,
          "writable": true
        },
        {
          "label": "Auth password",
          "property": "doc:password",
          "valueRequired": true,
          "writable": true
        },
        {
          "label": "Device Name",
          "property": "doc:deviceName",
          "valueRequired": true,
          "writable": true
        }
      ]
    }
  ]
}
```

# Public API

## Response to GET `/.well-known/core`

- `/`
  * `rt` = `http://schema.org/EntryPoint`

## Response to GET `/`

```
{
  "@context": "http://external/doc#",
  "@id": "coap://1.1.1.1/",
  "@type": "RelayDevice",
  "label": { "@value": "Relay #1010", "@language": "en" }
  "identifier": "e9704",
  "location": {
    "@type": "Place",
    "label": "1010"
  },
  "relayAction": "/relay"
}
```

## PUT Request to `/`

```
{
  "@context": "http://external/doc#",
  "@type": "RelayDevice",
  "location": {
    "@type": "Place",
    "label": "301"
  }
}
```

## Response to GET `/relay`

```
{
  "@context": "http://external/doc#",
  "@type": "TurnOff",
  "actionStatus": "CompletedActionStatus"
}
```

```
{
  "@context": "http://external/doc#",
  "@type": "TurnOn",
  "actionStatus": "CompletedActionStatus"
}
```

## PUT Request to `/relay`

```
{
  "@context": "http://external/doc#",
  "@type": "TurnOffAction"
}
```

```
{
  "@context": "http://external/doc#",
  "@type": "TurnOnAction"
}
```

# Configuration API

## Response to GET `/config`

```
{
  "@context": "http://external/doc#",
  "@id": "/config",
  "@type": "Configuration",
  "wifiName": "ISST",
  "wifiPassword": "ISSTpassword",
  "username": "superuser",
  "password": "strongpass",
  "deviceName": "My Device"
}
```