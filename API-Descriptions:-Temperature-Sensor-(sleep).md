```
{
  "@context": "https://w3id.org/semiot/device/commoncontext#",
  "@id": "http://external/doc#",
  "@type": "ApiDocumentation",
  "supportedClass": [
    {
      "@id": "doc:TempDevice",
      "subClassOf": "Device",
    }
  ]
}
```

```
{
  "@context": "http://external/doc#",
  "@type": "doc:TemperatureValue",
  "value": "15.6",
  "unitCode": "CEL",
  "systemInfo": {
    "@type": "doc:TempDevice",
    "identifier": "1231",
    "label": "Label",
    "location": {
      "@type": "Place",
      "label": "1010"
    }
  }
}
```

reconfiguration possible via switching to config (non-sleeping mode)