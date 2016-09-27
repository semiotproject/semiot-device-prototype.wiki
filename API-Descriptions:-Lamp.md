Below bodies of responses to requests to the given URLs are presented, including the .well-known/core URL.

## Response to GET `/.well-known/core`

- `/`
  * `rt` = `coap://1.1.1.1/doc#LampDevice`
- `/doc`
  * `rt` = `http://www.w3.org/ns/hydra/core#apiDocumentation`
- `/lighting`

## Response to GET `/`

```
{
  "@context": "coap://1.1.1.1/doc#",
  "@id": "coap://1.1.1.1/",
  "@type": "doc:LampDevice",
  "rdfs:label": "Lamp",
  "dcterms:identifier": "e9704afee1cf69a25b38fbc927ed7da9f0c23ac2"
  "doc:latestCommandResult": "/lighting",
  "schema:location": {
    "@type": "schema:Place",
    "rdfs:label": "1010"
  },
  "hydra:supportedOperation": {
    "hydra:method": "PUT",
    "expects": "doc:LampDevice",
    "returns": "doc:LampDevice"
  }
}
```

## PUT Request to `/`

```
{
  "@context": "coap://1.1.1.1/doc#",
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
    "doc": "coap://1.1.1.1/doc#",
    "ssn": "http://purl.oclc.org/NET/ssnx/ssn#",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "dcterms": "http://purl.org/dc/terms/",
    "semiot": "https://w3id.org/semiot/ontologies/semiot#",
    "hydra": "http://www.w3.org/ns/hydra/core#"
  },
  "@id": "apidoc:ApiDocumentation",
  "@type": "hydra:ApiDocumentation",
  "hydra:entrypoint": "coap://1.1.1.1/",
  "hydra:supportedClass": [
    {
      "@id": "doc:LampDevice",
      "@type": "ssn:Device",
      "semiot:hasPrototype": "http://example.com/prototypes/LampDevice",
      "hydra:supportedProperty": {
        "hydra:property": "schema:location",
        "hydra:writable": "true"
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
     "semiot:hasDateTime": "2015-...",
     "semiot:isResultOf": {
       "@type": "semiot-command:On",
       "semiot:forDevice": "coap://1.1.1.1/",
       "semiot:forProcess": "coap://1.1.1.1/lighting"
     }
   },
  "hydra:supportedOperation": {
    "hydra:method": "POST",
    "hydra:expects": [
      {
        "@type": "semiot:Command",
        "semiot:forProcess": "coap://1.1.1.1/lighting",
        "semiot:forDevice": "coap://1.1.1.1/",
        "rdfs:label": {
          "@language": "en",
          "@value": "Switch On"
        }
      },
      {
        "@type": "semiot:Command",
        "semiot:forProcess": "coap://1.1.1.1/lighting",
        "semiot:forDevice": "coap"://1.1.1.1/",
        "rdfs:label": {
          "@language": "en",
          "@value": "Switch Off"
        }
      }
    ],
    "hydra:returns": "semiot:CommandResult"
  }
}
```