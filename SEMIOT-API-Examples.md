# Table of contents

* [API Documentation](#api-documentation)
* [List of device](#list-of-devices)
* Devices
   * [A weather station](#a-weather-station)
   * [A lamp](#a-lamp)
* Collections
   * [Observations](#list-of-observations)
   * [Command results](#list-of-command-results)
* Commands
   * [Switch on a Lamp](#switch-on-a-lamp)
   * [Switch off a Lamp](#switch-off-a-lamp)

***

## API Documentation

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

## List of devices
<a href="#devices"></a>
```
{
  "@id": "https://demo.semiot.ru/systems",
  "@type": [
    "void:Dataset",
    "hydra:Collection"
  ],
  "void:classPartition": {
    "void:class": "ssn:System"
  },
  "hydra:member": [
    {
      "@id": "https://demo.semiot.ru/systems/1231231231231230",
      "@type": "apidoc:PlainLampResource",
      "dcterms:identifier": "1231231231231230",
      "rdfs:label": {
        "@language": "en",
        "@value": "Plain lamp / 1231231231231230"
      }
    },
    {
      "@id": "https://demo.semiot.ru/systems/271963756",
      "@type": "apidoc:NetatmoWeatherStationOutdoorModuleResource",
      "dcterms:identifier": "271963756",
      "rdfs:label": {
        "@language": "en",
        "@value": "Netatmo Weather Station (Outdoor module) / 271963756"
      }
    },
    {
      "@id": "https://demo.semiot.ru/systems/2401993400",
      "@type": "apidoc:NetatmoWeatherStationOutdoorModuleResource",
      "dcterms:identifier": "2401993400",
      "rdfs:label": {
        "@language": "en",
        "@value": "Netatmo Weather Station (Outdoor module) / 2401993400"
      }
    },
    {
      "@id": "https://demo.semiot.ru/systems/810597887",
      "@type": "apidoc:NetatmoWeatherStationOutdoorModuleResource",
      "dcterms:identifier": "810597887",
      "rdfs:label": {
        "@language": "en",
        "@value": "Netatmo Weather Station (Outdoor module) / 810597887"
      }
    },
    {
      "@id": "https://demo.semiot.ru/systems/2803855680",
      "@type": "apidoc:NetatmoWeatherStationOutdoorModuleResource",
      "dcterms:identifier": "2803855680",
      "rdfs:label": {
        "@language": "en",
        "@value": "Netatmo Weather Station (Outdoor module) / 2803855680"
      }
    },
    {
      "@id": "https://demo.semiot.ru/systems/1693101110",
      "@type": "apidoc:NetatmoWeatherStationOutdoorModuleResource",
      "dcterms:identifier": "1693101110",
      "rdfs:label": {
        "@language": "en",
        "@value": "Netatmo Weather Station (Outdoor module) / 1693101110"
      }
    }
  ],
  "@context": {
    "hydra": "http://www.w3.org/ns/hydra/core#",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "ssn": "http://purl.oclc.org/NET/ssnx/ssn#",
    "saref": "http://ontology.tno.nl/saref#",
    "void": "http://rdfs.org/ns/void#",
    "dcterms": "http://purl.org/dc/terms/",
    "qudt-quantity": "http://qudt.org/vocab/quantity#",
    "qudt-unit": "http://qudt.org/vocab/unit#",
    "qudt": "http://qudt.org/schema/qudt#",
    "proto": "http://w3id.org/semiot/ontologies/proto#",
    "dul": "http://www.loa-cnr.it/ontologies/DUL.owl#",
    "geo": "http://www.w3.org/2003/01/geo/wgs84_pos#",
    "apidoc": "https://demo.semiot.ru/doc#",
    "saref:hasState": {
      "@type": "@id"
    },
    "ssn:hasValue": {
      "@type": "@id"
    },
    "ssn:forProperty": {
      "@type": "@id"
    },
    "ssn:observes": {
      "@type": "@id"
    },
    "ssn:hasSubSystem": {
      "@type": "@id"
    },
    "proto:hasPrototype": {
      "@type": "@id"
    },
    "void:class": {
      "@type": "@id"
    },
    "hydra:member": {
      "@container": "@set"
    }
  }
}
```
## Devices

### A Weather Station
<a href="#weather-station"></a>
```
{
  "@id": "https://demo.semiot.ru/systems/271963756",
  "@type": [
    "rdfs:Resource",
    "apidoc:NetatmoWeatherStationOutdoorModuleResource",
    "ssn:System",
    "proto:Individual"
  ],
  "ssn:hasSubSystem": [
    {
      "@id": "https://demo.semiot.ru/systems/271963756/subsystems/271963756-temperature",
      "@type": [
        "rdfs:Resource",
        "ssn:SensingDevice",
        "proto:Individual",
        "ssn:System"
      ],
      "dcterms:identifier": "271963756-temperature",
      "proto:hasPrototype": "https://raw.githubusercontent.com/semiotproject/semiot-drivers/master/netatmo-weatherstation/src/main/resources/ru/semiot/platform/drivers/netatmo/weatherstation/prototype.ttl#NetatmoWeatherStationOutdoorModule-TemperatureSensor",
      "semiot:isSubSystemOf": {
        "@id": "https://demo.semiot.ru/systems/271963756"
      }
    },
    {
      "@id": "https://demo.semiot.ru/systems/271963756/subsystems/271963756-humidity",
      "@type": [
        "rdfs:Resource",
        "ssn:SensingDevice",
        "proto:Individual",
        "ssn:System"
      ],
      "dcterms:identifier": "271963756-humidity",
      "proto:hasPrototype": "https://raw.githubusercontent.com/semiotproject/semiot-drivers/master/netatmo-weatherstation/src/main/resources/ru/semiot/platform/drivers/netatmo/weatherstation/prototype.ttl#NetatmoWeatherStationOutdoorModule-HumiditySensor",
      "semiot:isSubSystemOf": {
        "@id": "https://demo.semiot.ru/systems/271963756"
      }
    }
  ],
  "dcterms:identifier": "271963756",
  "proto:hasPrototype": "https://raw.githubusercontent.com/semiotproject/semiot-drivers/master/netatmo-weatherstation/src/main/resources/ru/semiot/platform/drivers/netatmo/weatherstation/prototype.ttl#NetatmoWeatherStationOutdoorModule",
  "rdfs:label": {
    "@language": "en",
    "@value": "Netatmo Weather Station (Outdoor module) / 271963756"
  },
  "geo:location": {
    "@type": "geo:Point",
    "geo:alt": "17.0",
    "geo:lat": "59.9516235",
    "geo:long": "30.3019619"
  },
  "apidoc:observations": "https://demo.semiot.ru/systems/271963756/observations",
  "@context": {
    "hydra": "http://www.w3.org/ns/hydra/core#",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "ssn": "http://purl.oclc.org/NET/ssnx/ssn#",
    "void": "http://rdfs.org/ns/void#",
    "dcterms": "http://purl.org/dc/terms/",
    "qudt-quantity": "http://qudt.org/vocab/quantity#",
    "qudt-unit": "http://qudt.org/vocab/unit#",
    "qudt": "http://qudt.org/schema/qudt#",
    "proto": "http://w3id.org/semiot/ontologies/proto#",
    "dul": "http://www.loa-cnr.it/ontologies/DUL.owl#",
    "geo": "http://www.w3.org/2003/01/geo/wgs84_pos#",
    "semiot": "http://w3id.org/semiot/ontologies/semiot#",
    "apidoc": "https://demo.semiot.ru/doc#",
    "ssn:hasValue": {
      "@type": "@id"
    },
    "ssn:forProperty": {
      "@type": "@id"
    },
    "ssn:observes": {
      "@type": "@id"
    },
    "proto:hasPrototype": {
      "@type": "@id"
    },
    "apidoc:observations": {
      "@type": "@id"
    },
    "apidoc:commandResults": {
      "@type": "@id"
    },
    "ssn:hasSubSystem": {
      "@container": "@set"
    }
  }
}
```

### A Lamp
<a href="#lamp"></a>
```
{
  "@id": "https://demo.semiot.ru/systems/1231231231231230",
  "@type": [
    "rdfs:Resource",
    "ssn:System",
    "proto:Individual",
    "apidoc:PlainLampResource"
  ],
  "ssn:hasSubSystem": [
    {
      "@id": "https://demo.semiot.ru/systems/1231231231231230/subsystems/1231231231231230-actuator",
      "@type": [
        "semiot:ActuatingDevice",
        "rdfs:Resource",
        "semiot:Actuator",
        "proto:Individual",
        "ssn:System",
        "http://www.ontologydesignpatterns.org/ont/dul/DUL.owl#PhysicalObject"
      ],
      "dcterms:identifier": "1231231231231230-actuator",
      "proto:hasPrototype": "https://raw.githubusercontent.com/semiotproject/semiot-drivers/master/mock-plain-lamp/src/main/resources/ru/semiot/drivers/mocks/plainlamp/prototype.ttl#PlainLamp-Actuator"
    }
  ],
  "dcterms:identifier": "1231231231231230",
  "proto:hasPrototype": "https://raw.githubusercontent.com/semiotproject/semiot-drivers/master/mock-plain-lamp/src/main/resources/ru/semiot/drivers/mocks/plainlamp/prototype.ttl#PlainLamp",
  "semiot:supportedProcess": {
    "@id": "https://demo.semiot.ru/systems/1231231231231230/processes/light",
    "@type": [
      "semiot:Process",
      "semiot:ActuationProcess",
      "rdfs:Resource",
      "proto:Individual"
    ],
    "dcterms:identifier": "light",
    "proto:hasPrototype": "https://raw.githubusercontent.com/semiotproject/semiot-drivers/master/mock-plain-lamp/src/main/resources/ru/semiot/drivers/mocks/plainlamp/prototype.ttl#PlainLamp-Shine"
  },
  "rdfs:label": {
    "@language": "en",
    "@value": "Plain lamp / 1231231231231230"
  },
  "apidoc:observations": "https://demo.semiot.ru/systems/1231231231231230/observations",
  "@context": {
    "hydra": "http://www.w3.org/ns/hydra/core#",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "ssn": "http://purl.oclc.org/NET/ssnx/ssn#",
    "void": "http://rdfs.org/ns/void#",
    "dcterms": "http://purl.org/dc/terms/",
    "qudt-quantity": "http://qudt.org/vocab/quantity#",
    "qudt-unit": "http://qudt.org/vocab/unit#",
    "qudt": "http://qudt.org/schema/qudt#",
    "proto": "http://w3id.org/semiot/ontologies/proto#",
    "dul": "http://www.loa-cnr.it/ontologies/DUL.owl#",
    "geo": "http://www.w3.org/2003/01/geo/wgs84_pos#",
    "semiot": "http://w3id.org/semiot/ontologies/semiot#",
    "apidoc": "https://demo.semiot.ru/doc#",
    "ssn:hasValue": {
      "@type": "@id"
    },
    "ssn:forProperty": {
      "@type": "@id"
    },
    "ssn:observes": {
      "@type": "@id"
    },
    "proto:hasPrototype": {
      "@type": "@id"
    },
    "apidoc:observations": {
      "@type": "@id"
    },
    "apidoc:commandResults": {
      "@type": "@id"
    },
    "ssn:hasSubSystem": {
      "@container": "@set"
    }
  }
}
```

## Collections

### List of observations
```
{
  "@id": "https://demo.semiot.ru/systems/2401993400/observations?start=2016-06-09T09:15:41Z",
  "@type": [
    "void:Dataset",
    "hydra:PartialCollectionView"
  ],
  "hydra-filter:viewOf": {
    "@id": "https://demo.semiot.ru/systems/2401993400/observations",
    "@type": [
      "void:Dataset",
      "hydra:Collection"
    ],
    "void:classPartition": {
      "void:class": "ssn:Observation"
    },
    "hydra-filter:viewTemplate": {
      "@type": "hydra-filter:ViewTemplate",
      "hydra:mapping": [
        {
          "@type": "hydra-filter:DirectMapping",
          "hydra-filter:comparator": "hydra-filter:lessOrEquals",
          "hydra:property": "ssn:observationResultTime",
          "hydra:required": false,
          "hydra:variable": "end"
        },
        {
          "@type": "hydra-filter:DirectMapping",
          "hydra-filter:comparator": "hydra-filter:greaterOrEquals",
          "hydra:property": "ssn:observationResultTime",
          "hydra:required": true,
          "hydra:variable": "start"
        }
      ],
      "hydra:template": "/systems/2401993400/observations{?start,end}"
    },
    "hydra:operation": {
      "@type": "hydra-pubsub:SubscribeOperation",
      "hydra-pubsub:endpoint": {
        "@type": "xsd:anyURI",
        "@value": "wss://demo.semiot.ru/wamp"
      },
      "hydra-pubsub:protocol": {
        "@id": "hydra-pubsub:WAMP"
      },
      "hydra-pubsub:publishes": {
        "@id": "ssn:Observation"
      },
      "hydra-pubsub:topic": "2401993400.observations"
    }
  },
  "hydra:member": [
    {
      "@type": "ssn:Observation",
      "ssn:observationResult": {
        "@type": "ssn:SensorOutput",
        "ssn:hasValue": {
          "@type": "qudt:QuantityValue",
          "qudt:quantityValue": "5.3E1"
        },
        "ssn:isProducedBy": "https://demo.semiot.ru/systems/2401993400/subsystems/2401993400-humidity"
      },
      "ssn:observationResultTime": "2016-06-09T09:15:41Z",
      "ssn:observedBy": "https://demo.semiot.ru/systems/2401993400/subsystems/2401993400-humidity",
      "ssn:observedProperty": "http://w3id.org/qudt/vocab/quantity/ext#RelativeHumidity"
    },
    {
      "@type": "ssn:Observation",
      "ssn:observationResult": {
        "@type": "ssn:SensorOutput",
        "ssn:hasValue": {
          "@type": "qudt:QuantityValue",
          "qudt:quantityValue": "1.32E1"
        },
        "ssn:isProducedBy": "https://demo.semiot.ru/systems/2401993400/subsystems/2401993400-temperature"
      },
      "ssn:observationResultTime": "2016-06-09T09:15:41Z",
      "ssn:observedBy": "https://demo.semiot.ru/systems/2401993400/subsystems/2401993400-temperature",
      "ssn:observedProperty": "qudt-quantity:ThermodynamicTemperature"
    }
  ],
  "@context": {
    "hydra": "http://www.w3.org/ns/hydra/core#",
    "hydra-pubsub": "http://w3id.org/semiot/ontologies/hydra-pubsub#",
    "hydra-filter": "http://w3id.org/semiot/ontologies/hydra-filter#",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "ssn": "http://purl.oclc.org/NET/ssnx/ssn#",
    "saref": "http://ontology.tno.nl/saref#",
    "void": "http://rdfs.org/ns/void#",
    "dcterms": "http://purl.org/dc/terms/",
    "qudt-quantity": "http://qudt.org/vocab/quantity#",
    "qudt-unit": "http://qudt.org/vocab/unit#",
    "qudt": "http://qudt.org/schema/qudt#",
    "proto": "http://w3id.org/semiot/ontologies/proto#",
    "dul": "http://www.loa-cnr.it/ontologies/DUL.owl#",
    "geo": "http://www.w3.org/2003/01/geo/wgs84_pos#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "apidoc": "https://demo.semiot.ru/doc#",
    "ssn:hasValue": {
      "@type": "@id"
    },
    "void:class": {
      "@type": "@id"
    },
    "ssn:isProducedBy": {
      "@type": "@id"
    },
    "ssn:observedBy": {
      "@type": "@id"
    },
    "ssn:observedProperty": {
      "@type": "@id"
    },
    "ssn:observationResultTime": {
      "@type": "xsd:dateTime"
    },
    "hydra:member": {
      "@container": "@set"
    }
  }
}
```
### List of command results
```
{
  "@id": "https://demo.semiot.ru/systems/1231231231231230/processes/light/commandResults?start=2016-06-09T09:17:03.857Z",
  "@type": [
    "void:Dataset",
    "hydra:PartialCollectionView"
  ],
  "hydra-filter:viewOf": {
    "@id": "https://demo.semiot.ru/systems/1231231231231230/processes/light/commandResults",
    "@type": [
      "void:Dataset",
      "hydra:Collection"
    ],
    "void:classPartition": {
      "void:class": "semiot:CommandResult"
    },
    "hydra-filter:viewTemplate": {
      "@type": "hydra-filter:ViewTemplate",
      "hydra:mapping": [
        {
          "@type": "hydra-filter:DirectMapping",
          "hydra-filter:comparator": "hydra-filter:lessOrEquals",
          "hydra:property": "dul:hasEventTime",
          "hydra:required": false,
          "hydra:variable": "end"
        },
        {
          "@type": "hydra-filter:DirectMapping",
          "hydra-filter:comparator": "hydra-filter:greaterOrEquals",
          "hydra:property": "dul:hasEventTime",
          "hydra:required": true,
          "hydra:variable": "start"
        }
      ],
      "hydra:template": "/systems/1231231231231230/processes/light/commandResults{?start,end}"
    },
    "hydra:operation": {
      "@type": "hydra-pubsub:SubscribeOperation",
      "hydra-pubsub:endpoint": "wss://demo.semiot.ru/wamp",
      "hydra-pubsub:protocol": "hydra-pubsub:WAMP",
      "hydra-pubsub:publishes": "semiot:CommandResult",
      "hydra-pubsub:topic": "1231231231231230.commandresults.light"
    }
  },
  "hydra:member": [
    {
      "@type": "semiot:CommandResult",
      "semiot:isResultOf": {
        "@type": [
          "semiot:Command",
          "semiot:StopCommand"
        ],
        "dcterms:identifier": "light-stopcommand",
        "semiot:forProcess": "https://demo.semiot.ru/systems/1231231231231230/processes/light",
        "dul:associatedWith": "https://demo.semiot.ru/systems/1231231231231230"
      },
      "dul:hasEventTime": "2016-06-09T09:17:03.857Z",
      "dul:hasParticipant": "https://demo.semiot.ru/systems/1231231231231230"
    }
  ],
  "@context": {
    "hydra": "http://www.w3.org/ns/hydra/core#",
    "hydra-pubsub": "http://w3id.org/semiot/ontologies/hydra-pubsub#",
    "hydra-filter": "http://w3id.org/semiot/ontologies/hydra-filter#",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "ssn": "http://purl.oclc.org/NET/ssnx/ssn#",
    "saref": "http://ontology.tno.nl/saref#",
    "void": "http://rdfs.org/ns/void#",
    "dcterms": "http://purl.org/dc/terms/",
    "qudt-quantity": "http://qudt.org/vocab/quantity#",
    "qudt-unit": "http://qudt.org/vocab/unit#",
    "qudt": "http://qudt.org/schema/qudt#",
    "proto": "http://w3id.org/semiot/ontologies/proto#",
    "dul": "http://www.loa-cnr.it/ontologies/DUL.owl#",
    "geo": "http://www.w3.org/2003/01/geo/wgs84_pos#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "semiot": "http://w3id.org/semiot/ontologies/semiot#",
    "apidoc": "https://demo.semiot.ru/doc#",
    "ssn:hasValue": {
      "@type": "@id"
    },
    "void:class": {
      "@type": "@id"
    },
    "hydra-filter:viewOf": {
      "@type": "@id"
    },
    "hydra-pubsub:publishes": {
      "@type": "@id"
    },
    "hydra-pubsub:protocol": {
      "@type": "@id"
    },
    "hydra-pubsub:endpoint": {
      "@type": "xsd:anyURI"
    },
    "dul:associatedWith": {
      "@type": "@id"
    },
    "dul:hasParticipant": {
      "@type": "@id"
    },
    "semiot:forProcess": {
      "@type": "@id"
    },
    "hydra:member": {
      "@container": "@set"
    }
  }
}
```

## Commands

### Switch On a Lamp
```
{
    "@context": {
        "semiot": "http://w3id.org/semiot/ontologies/semiot#",
        "dcterms": "http://purl.org/dc/terms/",
        "dul": "http://www.loa-cnr.it/ontologies/DUL.owl#",
        "sh": "http://www.w3.org/ns/shacl#",
        "prototype": "https://raw.githubusercontent.com/semiotproject/semiot-drivers/master/mock-plain-lamp/src/main/resources/ru/semiot/drivers/mocks/plainlamp/prototype.ttl#",
        "semiot:forProcess": { "@type": "@id" },
        "dul:associatedWith": { "@type": "@id" },
        "semiot:forParameter": { "@type": "@id" }
    },
    "@type":  "semiot:StartCommand",
    "dul:associatedWith": "https://demo.semiot.ru/systems/1231231231231230", 
    "semiot:forProcess": "https://demo.semiot.ru/systems/1231231231231230/processes/light",
    "dcterms:identifier": "light-startcommand",
    "dul:hasParameter": [
        {
          "@type": "semiot:MappingParameter",
          "semiot:forParameter": "prototype:PlainLamp-Shine-Lumen",
          "dul:hasParameterDataValue": "890"
        },
        {
          "@type": "semiot:MappingParameter",
          "semiot:forParameter": "prototype:PlainLamp-Shine-Color",
          "dul:hasParameterDataValue": "4000"
        }
    ]
}
```

### Switch off a Lamp
```
{
    "@context": {
        "semiot": "http://w3id.org/semiot/ontologies/semiot#",
        "dcterms": "http://purl.org/dc/terms/",
        "dul": "http://www.loa-cnr.it/ontologies/DUL.owl#",
        "sh": "http://www.w3.org/ns/shacl#",
        "prototype": "https://raw.githubusercontent.com/semiotproject/semiot-drivers/master/mock-plain-lamp/src/main/resources/ru/semiot/drivers/mocks/plainlamp/prototype.ttl#",
        "semiot:forProcess": { "@type": "@id" },
        "dul:associatedWith": { "@type": "@id" },
        "semiot:forParameter": { "@type": "@id" }
    },
    "@type":  "semiot:StopCommand",
    "dul:associatedWith": "https://demo.semiot.ru/systems/1231231231231230", 
    "semiot:forProcess": "https://demo.semiot.ru/systems/1231231231231230/processes/light",
    "dcterms:identifier": "light-stopcommand",
}
```