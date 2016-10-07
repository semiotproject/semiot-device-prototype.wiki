Below bodies of responses to requests to the given URLs are presented, including the .well-known/core URL.

## Response to GET `/.well-known/core`

- `/`
  * `rt` = `http://schema.org/EntryPoint`

## Response to GET `/`

```
{
  "@context": "http://external/doc#",
  "@id": "coap://1.1.1.1/",
  "@type": "LampDevice",
  "label": "Lamp #1010",
  "identifier": "e9704",
  "schema:location": {
    "@type": "schema:Place",
    "label": "1010"
  },
  "shineAction": "/shine"
}
```

## PUT Request to `/`

```
{
  "@context": "http://external/doc#",
  "@type": "LampDevice",
  "schema:location": {
    "@type": "schema:Place",
    "label": "301"
  }
}
```

## Response to GET `http://external/doc`

```
{
  "@context": "https://w3id.org/semiot/device/commoncontext#",
  "@id": "http://external/doc#ApiDocumentation",
  "@type": "ApiDocumentation",
  "supportedClass": [
    {
      "@id": "http://external/doc#LampDevice",
      "subClassOf": "Device",
      "supportedProperty": {
        "property": "schema:location",
        "writable": "true",
        "label": "Location"
      },
      "supportedProperty": {
        "property": "label",
        "writable": "false",
        "label": "Label"
      },
      "supportedOperation": {
        "method": "PUT",
        "expects": "http://external/doc#LampDevice",
        "returns": "http://external/doc#LampDevice"
      },
      "supportedOperation": {
        "@type": "schema:ControlAction",
        "method": "POST",
        "label": "Turn on"
      }
    },
    {
      "@id": "http://external/doc#shineAction",
      "@type": "Link",
      "range": "schema:ControlAction",
      "supportedOperation": {
        "method": "GET",
        "returns": "schema:ControlAction"
      },
      "supportedOperation": {
        "method": "POST",
        "expects": "http://external/doc#TurnOnAction"
      },
      "supportedOperation": {
        "method": "POST",
        "expects": "http://external/doc#TurnOffAction"
      }
    },
    {
      "@id": "http://external/doc#TurnOnAction",
      "subClassOf": "schema:ControlAction",
      "label": "Turn on",
      "supportedProperty": {
        "@type": "schema:PropertyValueSpecification",
        "property": "http://external/doc#brightness",
        "label": "Brightness",
        "schema:valueRequired": "false",
        "schema:defaultValue": "50",
        "schema:minValue": "0",
        "schema:maxValue": "100"
      }
    },
    {
      "@id": "http://external/doc#TurnOffAction",
      "subClassOf": "schema:ControlAction",
      "label": "Turn off"
    }
  ]
}
```

## Response to GET `/shine`

```
{
  "@context": "http://external/doc#",
  "@type": "TurnOff",
  "schema:actionStatus": "schema:CompletedActionStatus"
}
```

```
{
  "@context": "http://external/doc#",
  "@type": "TurnOn",
  "schema:actionStatus": "schema:CompletedActionStatus",
  "brightness": 73
}
```

## PUT Request to `/shine`

```
{
  "@context": "http://external/doc#",
  "@type": "TurnOffAction"
}
```

```
{
  "@context": "http://external/doc#",
  "@type": "TurnOnAction",
  "brightness": 73
}
```