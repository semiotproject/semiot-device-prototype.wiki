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
  "location": {
    "@type": "Place",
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
  "location": {
    "@type": "Place",
    "label": "301"
  }
}
```

## Response to GET `http://external/doc`

```
{
  "@context": [
    "https://w3id.org/semiot/device/commoncontext#",
    {
      "doc": "http://external/doc#"
    }
  ],
  "@id": "doc:ApiDocumentation",
  "@type": "ApiDocumentation",
  "supportedClass": [
    {
      "@id": "doc:LampDevice",
      "subClassOf": "Device",
      "supportedProperty": {
        "property": "location",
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
        "expects": "doc:LampDevice",
        "returns": "doc:LampDevice"
      },
      "supportedOperation": {
        "@type": "ControlAction",
        "method": "POST",
        "label": "Turn on"
      }
    },
    {
      "@id": "doc:shineAction",
      "@type": "Link",
      "range": "ControlAction",
      "supportedOperation": {
        "method": "GET",
        "returns": "ControlAction"
      },
      "supportedOperation": {
        "method": "POST",
        "expects": "doc:TurnOnAction"
      },
      "supportedOperation": {
        "method": "POST",
        "expects": "doc:TurnOffAction"
      }
    },
    {
      "@id": "doc:TurnOnAction",
      "subClassOf": "ControlAction",
      "label": "Turn on",
      "supportedProperty": {
        "@type": "PropertyValueSpecification",
        "property": "doc:brightness",
        "label": "Brightness",
        "valueRequired": "false",
        "defaultValue": "50",
        "minValue": "0",
        "maxValue": "100"
      }
    },
    {
      "@id": "doc:TurnOffAction",
      "subClassOf": "ControlAction",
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
  "actionStatus": "CompletedActionStatus"
}
```

```
{
  "@context": "http://external/doc#",
  "@type": "TurnOn",
  "actionStatus": "CompletedActionStatus",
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