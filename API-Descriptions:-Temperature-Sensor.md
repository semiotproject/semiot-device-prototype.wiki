Below bodies of responses to requests to the given URLs are presented, including the `.well-known/core` URL.

## `/.well-known/core`

- `/`
  * `rt` = `coap://1.1.1.1/doc#TempDevice`
- `/doc`
  * `rt` = `http://www.w3.org/ns/hydra/core#apiDocumentation`
- `/senstemp`
  * `rt` = `` (?)

## `/`

```
{
  "@context": "coap://1.1.1.1/doc#",
  "@id": "coap://1.1.1.1/temperatureDevice",
  "@type": "coap://1.1.1.1/doc#TempDevice",
  "dcterms:identifier": "e9704afee1cf69a25b38fbc927ed7da9f0c23ac2",
  "rdfs:label": "New device label",
  "doc:latestProcessOutput": "/temperatureDevice/temperatureObservation"
}
```

## `/doc`

```

  "@context": {
    "doc": "coap://1.1.1.1/doc#",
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
      "@id": "doc:TempDevice",
      "@type": "ssn:Device",
      "semiot:hasPrototype": "http://example.com/prototypes/TempDevice",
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

## `/senstemp`

```
{
  "@context": "coap://1.1.1.1/doc#",
  "@id": "coap://1.1.1.1/temperatureDevice/temperatureObservation",
  "@type": "http://example.com/prototypes/TempDevice#SensingTemp",
  "doc:latestProcessOutput": {
     "@type": ["semiot:ProcessOutput", "ssn:Observation"],
     "ssn:observationResultTime": "2015-...",
     "ssn:observationResult": {
       "ssn:hasValue": {
         "qudt:quantityValue": "13.1"
       }
     }
   }
}
```