Below bodies of responses to requests to the given URLs are presented, including the `.well-known/core` URL.

## Response to GET `/.well-known/core`

- `/`
  * `rt` = `http://schema.org/EntryPoint`
- `/temperatureValue`
  * `rt` = `http://external/doc#TemperatureValue`

## Response to GET `/`

```
{
  "@context": "http://external/doc#",
  "@id": "coap://1.1.1.1/",
  "@type": "http://external/doc#TempDevice",
  "dcterms:identifier": "e9704",
  "rdfs:label": "Temperature Device",
  "schema:location": {
    "@type": "schema:Place",
    "rdfs:label": "1010"
  },
  "doc:temperature": "/temperatureValue"
}
```

## PUT Request to `/`

```
{
  "@context": "coap://external/doc#",
  "@type": "doc:TempDevice",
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
    "doc": "http://external/doc#",
    "ssn": "http://purl.oclc.org/NET/ssnx/ssn#",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "dcterms": "http://purl.org/dc/terms/",
    "hydra": "http://www.w3.org/ns/hydra/core#",
    "schema": "http://schema.org/"
  },
  "@id": "http://external/doc#ApiDocumentation",
  "@type": "hydra:ApiDocumentation",
  "hydra:supportedClass": [
    {
      "@id": "doc:TempDevice",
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
        "hydra:expects": "doc:TempDevice",
        "hydra:returns": "doc:TempDevice"
      }
    },
    {
      "@id": "doc:temperature",
      "@type": "hydra:Link",
      "rdfs:range": {
        "@id": "doc:TemperatureValue",
        "rdfs:subClassOf": "schema:QuantitativeValue",
        "rdfs:label": "Temperature (C)"
      }
    }
  ]
}
```
## Response to GET `/temperatureValue`

```
{
  "@context": "coap://external/doc#",
  "@type": "doc:TemperatureObservation",
  "schema:value": "15.6",
  "schema:unitCode": "CEL"
}
```