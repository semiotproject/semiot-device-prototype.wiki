Below bodies of responses to requests to the given URLs are presented, including the .well-known/core URL.

## Response to GET `/.well-known/core`

- `/`
  * `rt` = `http://schema.org/EntryPoint`

## Response to GET `/`

```
{
  "@context": "http://external/doc#",
  "@id": "coap://1.1.1.1/",
  "@type": "doc:LampDevice",
  "rdfs:label": "Lamp #1010",
  "dcterms:identifier": "e9704",
  "schema:location": {
    "@type": "schema:Place",
    "rdfs:label": "1010"
  },
  "doc:shineAction": "/shine"
}
```

## PUT Request to `/`

```
{
  "@context": "http://external/doc#",
  "@type": "doc:LampDevice",
  "schema:location": {
    "@type": "schema:Place",
    "rdfs:label": "301"
  }
}
```

## Response to GET `http://external/doc`

```
{
  "@context": {
    "doc": "coap://external/doc#",
    "schema": "http://schema.org/",
    "ssn": "http://purl.oclc.org/NET/ssnx/ssn#",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "dcterms": "http://purl.org/dc/terms/",
    "hydra": "http://www.w3.org/ns/hydra/core#"
  },
  "@id": "http://external/doc#ApiDocumentation",
  "@type": "hydra:ApiDocumentation",
  "hydra:supportedClass": [
    {
      "@id": "doc:LampDevice",
      "rdfs:subClassOf": "ssn:Device",
      "hydra:supportedProperty": {
        "hydra:property": "schema:location",
        "hydra:writable": "true",
        "rdfs:label": "Location"
      },
      "hydra:supportedProperty": {
        "hydra:property": "rdfs:label",
        "hydra:writable": "false",
        "rdfs:label": "Label"
      },
      "hydra:supportedOperation": {
        "hydra:method": "PUT",
        "hydra:expects": "doc:LampDevice",
        "hydra:returns": "doc:LampDevice"
      },
      "hydra:supportedOperation": {
        "@type": "schema:ControlAction",
        "hydra:method": "POST",
        "rdfs:label": "Turn on"
      }
    },
    {
      "@id": "doc:shineAction",
      "@type": "hydra:Link",
      "rdfs:range": "schema:ControlAction",
      "hydra:supportedOperation": {
        "hydra:method": "GET",
        "hydra:returns": "schema:ControlAction"
      },
      "hydra:supportedOperation": {
        "hydra:method": "POST",
        "hydra:expects": "doc:TurnOnAction"
      },
      "hydra:supportedOperation": {
        "hydra:method": "POST",
        "hydra:expects": "doc:TurnOffAction"
      }
    },
    {
      "@id": "doc:TurnOnAction",
      "rdfs:subClassOf": "schema:ControlAction",
      "rdfs:label": "Turn on",
      "hydra:supportedProperty": {
        "@type": "schema:PropertyValueSpecification",
        "hydra:property": "doc:brightness",
        "rdfs:label": "Brightness",
        "schema:valueRequired": "false",
        "schema:defaultValue": "50",
        "schema:minValue": "0",
        "schema:maxValue": "100"
      }
    },
    {
      "@id": "doc:TurnOffAction",
      "rdfs:subClassOf": "schema:ControlAction",
      "rdfs:label": "Turn off"
    }
  ]
}
```

## Response to GET `/shine`

```
{
  "@context": "http://external/doc#",
  "@type": "doc:TurnOff",
  "schema:actionStatus": "schema:CompletedActionStatus"
}
```

```
{
  "@context": "http://external/doc#",
  "@type": "doc:TurnOn",
  "schema:actionStatus": "schema:CompletedActionStatus",
  "doc:brightness": "73"
}
```

## PUT Request to `/shine`

```
{
  "@context": "http://external/doc#",
  "@type": "doc:TurnOffAction"
}
```

```
{
  "@context": "http://external/doc#",
  "@type": "doc:TurnOnAction",
  "doc:brightness": "73"
}
```