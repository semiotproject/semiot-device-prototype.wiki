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
  "rdfs:label": "Lamp",
  "dcterms:identifier": "e9704",
  "schema:location": {
    "@type": "schema:Place",
    "rdfs:label": "1010"
  },
  "schema:potentialAction": "/shine"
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
    "ssn": "http://purl.oclc.org/NET/ssnx/ssn#",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "dcterms": "http://purl.org/dc/terms/",
    "semiot": "https://w3id.org/semiot/ontologies/semiot#",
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
      }
    }
  ],
  "schema:potentialAction": [
    {      
      "@id": "doc:TurnOn",
      "schema:actionStatus": "schema:PotentialActionStatus",
      "rdfs:label": "Turn on lamp",
      "brightness-input": {
        "@type": "PropertyValueSpecification",
        "rdfs:label": "Brightness",
        "valueRequired": "false",
        "defaultValue": "50",
        "minValue": "0",
        "maxValue": "100"
      },
      "brightness-output": {
        "@type": "PropertyValueSpecification",
        "rdfs:label": "Brightness",
        "valueRequired": "true"
      }
    },
    {
      "@id": "doc:TurnOff",
      "schema:actionStatus": "schema:PotentialActionStatus",
      "rdfs:label": "Turn off lamp"      
    }
  ]
}
```

## Response to GET `/shine`

```
{
  "@context": "http://external/doc#",
  "@type": "doc:TurnOff",
  "actionStatus": "CompletedActionStatus"
}
```

```
{
  "@context": "http://external/doc#",
  "@type": "doc:TurnOn",
  "actionStatus": "CompletedActionStatus",
  "brightness": "73"
}
```

## PUT Request to `/shine`

```
{
  "@context": "http://external/doc#",
  "@type": "doc:TurnOff"
}
```

```
{
  "@context": "http://external/doc#",
  "@type": "doc:TurnOn"  
  "brightness": "73"
}
```