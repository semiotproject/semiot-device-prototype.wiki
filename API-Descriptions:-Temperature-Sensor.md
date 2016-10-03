Below bodies of responses to requests to the given URLs are presented, including the `.well-known/core` URL.

## Response to GET `/.well-known/core`

- `/`
  * `rt` = `http://schema.org/EntryPoint`
- `/sensetemp`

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
  "hydra:supportedClass": [
    {
      "@id": "doc:TempDevice",
      "@type": "hydra:Class",
      "rdfs:subClassOf": "ssn:Device",
      "hydra:supportedProperty": {
        "hydra:property": "schema:location",
        "hydra:writable": "true"
      },
      "hydra:supportedProperty": {
        "hydra:property": "rdfs:label",
        "hydra:writable": "false"
      }
    },
    {
      "@id": "doc:temperature",
      "@type": "hydra:Link",
      "rdfs:domain": "doc:TempDevice",
      "rdfs:range": {
        "@id": "doc:TemperatureObservation",
        "@type": "hydra:Class",
        "rdfs:subClassOf": "ssn:Observation",
        "rdfs:label": "Temperature (C)",
        "hydra:supportedProperty": {
          "hydra:property": "ssn:hasValue",
        }
      }
    },
    {
      "@id": "ssn:hasValue",
      "@type": "hydra:Link",
      "rdfs:domain": "ssn:Observation",
      "rdfs:range": "schema:QuantitativeValue"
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