```
{
  "@id": "apidoc:ApiDocumentation",
  "@type": "hydra:ApiDocumentation",
  "hydra:entrypoint": "https://demo.semiot.ru",
  "hydra:supportedClass": [
    {
      "@id": "apidoc:PlainLamp-ActuatorResource",
      "@type": [
        "ssn:System",
        "proto:Individual",
        "hydra:Class"
      ],
      "proto:hasPrototype": "https://raw.githubusercontent.com/semiotproject/semiot-drivers/master/mock-plain-lamp/src/main/resources/ru/semiot/drivers/mocks/plainlamp/prototype.ttl#PlainLamp-Actuator",
      "hydra:supportedProperty": {
        "hydra:property": "dcterms:identifier"
      }
    },
    {
      "@id": "apidoc:PlainLampResource",
      "@type": [
        "ssn:System",
        "proto:Individual",
        "hydra:Class"
      ],
      "proto:hasPrototype": "https://raw.githubusercontent.com/semiotproject/semiot-drivers/master/mock-plain-lamp/src/main/resources/ru/semiot/drivers/mocks/plainlamp/prototype.ttl#PlainLamp",
      "semiot:supportedProcess": {
        "@id": "https://demo.semiot.ru/systems/1231231231231230/processes/light",
        "@type": [
          "rdfs:Resource",
          "semiot:ActuationProcess",
          "proto:Individual",
          "semiot:Process"
        ],
        "dcterms:identifier": "light",
        "proto:hasPrototype": "https://raw.githubusercontent.com/semiotproject/semiot-drivers/master/mock-plain-lamp/src/main/resources/ru/semiot/drivers/mocks/plainlamp/prototype.ttl#PlainLamp-Shine",
        "hydra:supportedOperation": {
          "@type": "hydra:Operation",
          "hydra:expects": [
            {
              "@type": [
                "rdfs:Resource",
                "semiot:Command",
                "semiot:StopCommand"
              ],
              "dcterms:identifier": "light-stopcommand",
              "rdfs:label": {
                "@language": "en",
                "@value": "Turn off the light"
              }
            },
            {
              "@type": [
                "rdfs:Resource",
                "semiot:Command",
                "semiot:StartCommand"
              ],
              "dcterms:identifier": "light-startcommand",
              "dul:hasParameter": [
                {
                  "@type": [
                    "http://www.ontologydesignpatterns.org/ont/dul/DUL.owl#Parameter",
                    "rdfs:Resource",
                    "semiot:MappingParameter",
                    "sh:Shape"
                  ],
                  "semiot:forParameter": {
                    "@id": "https://raw.githubusercontent.com/semiotproject/semiot-drivers/master/mock-plain-lamp/src/main/resources/ru/semiot/drivers/mocks/plainlamp/prototype.ttl#PlainLamp-Shine-Lumen"
                  },
                  "sh:property": {
                    "sh:datatype": {
                      "@id": "xsd:integer"
                    },
                    "sh:defaultValue": 890,
                    "sh:name": {
                      "@language": "en",
                      "@value": "Brightness"
                    },
                    "sh:predicate": "dul:hasParameterDataValue"
                  }
                },
                {
                  "@type": [
                    "rdfs:Resource",
                    "http://www.ontologydesignpatterns.org/ont/dul/DUL.owl#Parameter",
                    "semiot:MappingParameter",
                    "sh:Shape"
                  ],
                  "semiot:forParameter": {
                    "@id": "https://raw.githubusercontent.com/semiotproject/semiot-drivers/master/mock-plain-lamp/src/main/resources/ru/semiot/drivers/mocks/plainlamp/prototype.ttl#PlainLamp-Shine-Color"
                  },
                  "sh:property": {
                    "sh:datatype": {
                      "@id": "xsd:integer"
                    },
                    "sh:defaultValue": 4000,
                    "sh:name": {
                      "@language": "en",
                      "@value": "Color temperature"
                    },
                    "sh:predicate": "dul:hasParameterDataValue"
                  }
                }
              ],
              "rdfs:label": {
                "@language": "en",
                "@value": "Turn on the light"
              }
            }
          ],
          "hydra:method": "POST",
          "hydra:returns": "semiot:CommandResult"
        }
      },
      "hydra:supportedProperty": [
        {
          "hydra:property": "dcterms:identifier"
        },
        {
          "hydra:property": "rdfs:label"
        }
      ]
    },
    {
      "@id": "apidoc:observations",
      "@type": "hydra:Link",
      "rdfs:domain": "ssn:System",
      "rdfs:range": {
        "@type": [
          "sh:Shape",
          "hydra:Collection"
        ],
        "sh:property": {
          "sh:class": "ssn:Observation",
          "sh:predicate": "hydra:member"
        }
      },
      "hydra:supportedOperation": {
        "@type": "hydra:Operation",
        "hydra:method": "GET",
        "hydra:returns": "hydra:Collection"
      }
    },
    {
      "@id": "apidoc:NetatmoWeatherStationOutdoorModuleResource",
      "@type": [
        "ssn:System",
        "proto:Individual",
        "hydra:Class"
      ],
      "proto:hasPrototype": "https://raw.githubusercontent.com/semiotproject/semiot-drivers/master/netatmo-weatherstation/src/main/resources/ru/semiot/platform/drivers/netatmo/weatherstation/prototype.ttl#NetatmoWeatherStationOutdoorModule",
      "hydra:supportedProperty": [
        {
          "hydra:property": "dcterms:identifier"
        },
        {
          "hydra:property": "rdfs:label"
        }
      ]
    },
    {
      "@id": "apidoc:commandResults",
      "@type": "hydra:Link",
      "rdfs:domain": "ssn:System",
      "rdfs:range": {
        "@type": [
          "sh:Shape",
          "hydra:Collection"
        ],
        "sh:property": {
          "sh:class": "semiot:CommandResult",
          "sh:predicate": "hydra:member"
        }
      },
      "hydra:supportedOperation": {
        "@type": "hydra:Operation",
        "hydra:method": "GET",
        "hydra:returns": "hydra:Collection"
      }
    },
    {
      "@id": "apidoc:NetatmoWeatherStationOutdoorModule-TemperatureSensorResource",
      "@type": [
        "ssn:System",
        "proto:Individual",
        "hydra:Class"
      ],
      "proto:hasPrototype": "https://raw.githubusercontent.com/semiotproject/semiot-drivers/master/netatmo-weatherstation/src/main/resources/ru/semiot/platform/drivers/netatmo/weatherstation/prototype.ttl#NetatmoWeatherStationOutdoorModule-TemperatureSensor",
      "hydra:supportedProperty": {
        "hydra:property": "dcterms:identifier"
      }
    },
    {
      "@id": "apidoc:EntryPoint",
      "@type": "hydra:Class",
      "hydra:supportedOperation": {
        "@type": "hydra:Operation",
        "hydra:method": "GET",
        "hydra:returns": "apidoc:EntryPoint"
      },
      "hydra:supportedProperty": {
        "hydra:property": {
          "@id": "apidoc:systems",
          "@type": "hydra:Link",
          "rdfs:domain": "apidoc:EntryPoint",
          "rdfs:range": {
            "@type": [
              "sh:Shape",
              "hydra:Collection"
            ],
            "sh:property": {
              "sh:class": [
                "apidoc:PlainLampResource",
                "apidoc:PlainLamp-ActuatorResource",
                "apidoc:NetatmoWeatherStationOutdoorModule-TemperatureSensorResource",
                "apidoc:NetatmoWeatherStationOutdoorModule-HumiditySensorResource",
                "apidoc:NetatmoWeatherStationOutdoorModuleResource",
                "ssn:System"
              ],
              "sh:predicate": "hydra:member"
            }
          },
          "hydra:supportedOperation": {
            "@type": "hydra:Operation",
            "hydra:method": "GET",
            "hydra:returns": "hydra:Collection"
          }
        }
      }
    },
    {
      "@id": "apidoc:NetatmoWeatherStationOutdoorModule-HumiditySensorResource",
      "@type": [
        "ssn:System",
        "proto:Individual",
        "hydra:Class"
      ],
      "proto:hasPrototype": "https://raw.githubusercontent.com/semiotproject/semiot-drivers/master/netatmo-weatherstation/src/main/resources/ru/semiot/platform/drivers/netatmo/weatherstation/prototype.ttl#NetatmoWeatherStationOutdoorModule-HumiditySensor",
      "hydra:supportedProperty": {
        "hydra:property": "dcterms:identifier"
      }
    }
  ],
  "@context": {
    "hydra": "http://www.w3.org/ns/hydra/core#",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "sp": "http://spinrdf.org/sp#",
    "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
    "dul": "http://www.loa-cnr.it/ontologies/DUL.owl#",
    "ssn": "http://purl.oclc.org/NET/ssnx/ssn#",
    "san": "https://www.irit.fr/recherches/MELODI/ontologies/SAN#",
    "proto": "http://w3id.org/semiot/ontologies/proto#",
    "void": "http://rdfs.org/ns/void#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "sh": "http://www.w3.org/ns/shacl#",
    "geo": "http://www.w3.org/2003/01/geo/wgs84_pos#",
    "dcterms": "http://purl.org/dc/terms/",
    "semiot": "http://w3id.org/semiot/ontologies/semiot#",
    "qudt-unit": "http://qudt.org/vocab/unit#",
    "qudt-quantity": "http://qudt.org/vocab/quantity#",
    "qudt-quantity-ext": "http://w3id.org/qudt/vocab/quantity/ext#",
    "apidoc": "https://demo.semiot.ru/doc#",
    "hydra:entrypoint": {
      "@type": "@id"
    },
    "hydra:property": {
      "@type": "@id"
    },
    "hydra:returns": {
      "@type": "@id"
    },
    "hydra:supportedProperty": {
      "@type": "@id"
    },
    "rdfs:domain": {
      "@type": "@id"
    },
    "rdfs:range": {
      "@type": "@id"
    },
    "rdfs:subClassOf": {
      "@type": "@id"
    },
    "hydra:required": {
      "@type": "xsd:boolean"
    },
    "void:classPartition": {
      "@type": "@id"
    },
    "void:class": {
      "@type": "@id"
    },
    "proto:hasPrototype": {
      "@type": "@id"
    },
    "sh:class": {
      "@type": "@id"
    },
    "sh:predicate": {
      "@type": "@id"
    },
    "sh:property": {
      "@type": "@id"
    }
  }
}
```