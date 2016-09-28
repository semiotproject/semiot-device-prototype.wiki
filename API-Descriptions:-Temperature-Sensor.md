Below bodies of responses to requests to the given URLs are presented, including the `.well-known/core` URL.

## Response to GET `/.well-known/core`

- `/`
  * `rt` = `coap://1.1.1.1/doc#TempDevice`
- `/doc`
  * `rt` = `http://www.w3.org/ns/hydra/core#apiDocumentation`
- `/sensetemp`

## Response to GET `/`

```
{
  "@context": "coap://1.1.1.1/doc#",
  "@id": "coap://1.1.1.1/",
  "@type": "coap://1.1.1.1/doc#TempDevice",
  "dcterms:identifier": "e9704afee1cf69a25b38fbc927ed7da9f0c23ac2",
  "rdfs:label": "Temperature Device",
  "semiot:supportedProcess": "coap://1.1.1.1/sensetemp",
  "schema:location": {
    "@type": "schema:Place",
    "rdfs:label": "1010"
  }
}
```

## Response to GET `/doc`

```
{
  "@context": {
    "doc": "coap://1.1.1.1/doc#",
    "qudt": "http://qudt.org/schema/qudt#",
    "qudt-quantity": "http://qudt.org/vocab/quantity#",
    "ssn": "http://purl.oclc.org/NET/ssnx/ssn#",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "dcterms": "http://purl.org/dc/terms/",
    "semiot": "https://w3id.org/semiot/ontologies/semiot#",
    "hydra": "http://www.w3.org/ns/hydra/core#",
    "schema": "http://schema.org/"
  },
  "@id": "doc:ApiDocumentation",
  "@type": "hydra:ApiDocumentation",
  "hydra:entrypoint": "coap://1.1.1.1/",
  "hydra:supportedClass": [
    {
      "@id": "doc:TempDevice",
      "@type": "ssn:Device",
      "semiot:hasPrototype": "http://example.com/prototypes/TempDevice",
      "hydra:supportedProperty": {
        "hydra:property": "schema:location",
        "hydra:writable": "true"
      }
    },
    {
      "@id": "doc:latestProcessOutput",
      "@type": "hydra:Link",
      "rdfs:domain": "semiot:Process",
      "rdfs:range": "semiot:ProcessOutput"
    }
  ]
}
```

## Response to GET `/sensetemp`

```
{
  "@context": "coap://1.1.1.1/doc#",
  "@id": "coap://1.1.1.1/sensetemp",
  "@type": "http://example.com/prototypes/TempDevice#SensingTemp",
  "doc:latestProcessOutput": {
     "@type": ["semiot:ProcessOutput", "ssn:Observation"],
       "ssn:observationResult": {
       "ssn:hasValue": {
         "qudt:quantityValue": "13.1"
       }
     },
     "ssn:observedProperty": "qudt-quantity:ThermodynamicTemperature"
   }
}
```