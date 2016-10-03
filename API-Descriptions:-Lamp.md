Below bodies of responses to requests to the given URLs are presented, including the .well-known/core URL.

## Response to GET `/.well-known/core`

- `/`
  * `rt` = `http://schema.org/EntryPoint`

## Response to GET `/`

```
{
  "@context": "coap://external/doc#",
  "@id": "coap://1.1.1.1/",
  "@type": "doc:LampDevice",
  "rdfs:label": "Lamp",
  "dcterms:identifier": "e9704"
  "schema:location": {
    "@type": "schema:Place",
    "rdfs:label": "1010"
  }
}
```

## PUT Request to `/`

```
{
  "@context": "coap://external/doc#",
  "@type": "doc:LampDevice",
  "schema:location": {
    "@type": "schema:Place",
    "rdfs:label": "301"
  }
}
```

## Response to GET `/doc`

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
  "@id": "doc:ApiDocumentation",
  "@type": "hydra:ApiDocumentation",
  "hydra:supportedClass": [
    {
      "@id": "doc:LampDevice",
      "rdfs:subClassOf": "ssn:Device",
      "hydra:supportedProperty": {
        "hydra:property": "schema:location",
        "hydra:writable": "true",
        "rdfs:label": "Device location"
      },
      "hydra:supportedProperty": {
        "hydra:property": "rdfs:label",
        "hydra:writable": "false",
        "rdfs:label": "Device label"
      },
      "hydra:supportedOperation": {
        "hydra:method": "PUT",
        "hydra:expects": "doc:LampDevice"
      }
    },
    {
      "@id": "doc:latestCommandResult",
      "@type": "hydra:Link",
      "rdfs:domain": "semiot:Process",
      "rdfs:range": "semiot:CommandResult"
    }
  ]
}
```

## Response to GET `/lighting`

```
{
  "@context": "coap://1.1.1.1/doc#",
  "@id": "coap://1.1.1.1/lighting",
  "@type": "http://example.com/prototypes/LampDevice#Lighting",
  "doc:latestCommandResult": {
     "@type": "semiot:CommandResult",
     "semiot:isResultOf": {
       "@type": "semiot-command:OnCommand"
     }
   },
  "hydra:supportedOperation": {
    "hydra:method": "POST",
    "hydra:expects": [
      {
        "@type": "semiot-command:OnCommand"
      },
      {
        "@type": "semiot-command:OffCommand"
      }
    ],
    "hydra:returns": "semiot:CommandResult"
  }
}
```