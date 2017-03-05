## API v0.5.0-alpha
Current version provides only stubs. Full implementation will come in beta. Watch for version changes as the API in alpha is not stable. The following description is in OpenAPI:
```json
{  
   "swagger":"2.0",
   "info":{  
      "description":"KnowledgeBase API allows to fetch information about products and services offered by RSI project from external sources (i.e. websites). This project is non-commercial, made in learning purposes.",
      "version":"0.5.0-alpha",
      "title":"RSI fishery project 3rd module API (KnowledgeBase)",
      "contact":{  
         "name":"Damian Terlecki, T3r1jj@github",
         "url":"https://gitlab.com/Druzyna-A/KnowledgeBase",
         "email":"terleckidamian1@gmail.com"
      }
   },
   "host":"fishery-knowledge-base.herokuapp.com",
   "basePath":"/",
   "tags":[  
      {  
         "name":"fishery",
         "description":"Operations about fisheries"
      },
      {  
         "name":"article",
         "description":"Articles about fishing from external resources"
      },
      {  
         "name":"fish",
         "description":"Operations about fishes"
      }
   ],
   "paths":{  
      "/article":{  
         "get":{  
            "tags":[  
               "article"
            ],
            "summary":"Fetch articles by title, description and/or author",
            "operationId":"fetchArticlesUsingGET",
            "consumes":[  
               "application/json"
            ],
            "produces":[  
               "application/json"
            ],
            "parameters":[  
               {  
                  "name":"titleRegex",
                  "in":"query",
                  "description":"Regex for searching by title",
                  "required":false,
                  "type":"string"
               },
               {  
                  "name":"descriptionRegex",
                  "in":"query",
                  "description":"Regex for searching by description",
                  "required":false,
                  "type":"string"
               },
               {  
                  "name":"authorRegex",
                  "in":"query",
                  "description":"Regex for searching by author",
                  "required":false,
                  "type":"string"
               }
            ],
            "responses":{  
               "200":{  
                  "description":"List of found articles",
                  "schema":{  
                     "type":"array",
                     "items":{  
                        "$ref":"#/definitions/Article"
                     }
                  }
               },
               "404":{  
                  "description":"Articles not found"
               }
            }
         }
      },
      "/fish":{  
         "get":{  
            "tags":[  
               "fish"
            ],
            "summary":"Fetch all fish names",
            "operationId":"fetchFishesUsingGET",
            "consumes":[  
               "application/json"
            ],
            "produces":[  
               "application/json"
            ],
            "responses":{  
               "200":{  
                  "description":"Fish names",
                  "schema":{  
                     "type":"array",
                     "items":{  
                        "type":"string"
                     }
                  }
               }
            }
         }
      },
      "/fish/exists":{  
         "get":{  
            "tags":[  
               "fish"
            ],
            "summary":"Check if the fish can live at given coordinates",
            "operationId":"existsUsingGET",
            "consumes":[  
               "application/json"
            ],
            "produces":[  
               "application/json"
            ],
            "parameters":[  
               {  
                  "name":"name",
                  "in":"query",
                  "description":"Name of the fish",
                  "required":true,
                  "type":"string"
               },
               {  
                  "name":"lat",
                  "in":"query",
                  "description":"Fishery latitude coordinate",
                  "required":true,
                  "type":"number",
                  "format":"double"
               },
               {  
                  "name":"lng",
                  "in":"query",
                  "description":"Fishery longtitude coordinate",
                  "required":true,
                  "type":"number",
                  "format":"double"
               }
            ],
            "responses":{  
               "200":{  
                  "description":"Fish can live at give coordinates",
                  "schema":{  
                     "type":"boolean"
                  }
               },
               "204":{  
                  "description":"Unknown if fish can live there",
                  "schema":{  
                     "type":"boolean"
                  }
               },
               "404":{  
                  "description":"Not found fish with such name"
               }
            }
         }
      },
      "/fish/images":{  
         "get":{  
            "tags":[  
               "fish"
            ],
            "summary":"Fetch additional images of fish by name",
            "operationId":"fetchFishImagesUsingGET",
            "consumes":[  
               "application/json"
            ],
            "produces":[  
               "application/json"
            ],
            "parameters":[  
               {  
                  "name":"name",
                  "in":"query",
                  "description":"Name of the fish",
                  "required":true,
                  "type":"string"
               }
            ],
            "responses":{  
               "200":{  
                  "description":"Images of fish",
                  "schema":{  
                     "type":"array",
                     "items":{  
                        "type":"string"
                     }
                  }
               },
               "404":{  
                  "description":"No images about fish with such name"
               }
            }
         }
      },
      "/fish/protection":{  
         "get":{  
            "tags":[  
               "fish"
            ],
            "summary":"Fetch additional protection information about fish by name",
            "operationId":"fetchFishProtectionsUsingGET",
            "consumes":[  
               "application/json"
            ],
            "produces":[  
               "application/json"
            ],
            "parameters":[  
               {  
                  "name":"name",
                  "in":"query",
                  "description":"Name of the fish",
                  "required":true,
                  "type":"string",
                  "enum":[  
                     "string"
                  ]
               }
            ],
            "responses":{  
               "200":{  
                  "description":"Information about fish protection",
                  "schema":{  
                     "type":"array",
                     "items":{  
                        "$ref":"#/definitions/Protection"
                     }
                  }
               },
               "204":{  
                  "description":"No information about protection protection (fish not protected AFAIK)",
                  "schema":{  
                     "type":"array",
                     "items":{  
                        "$ref":"#/definitions/Protection"
                     }
                  }
               },
               "404":{  
                  "description":"No information about fish with such name"
               }
            }
         }
      },
      "/fish/{name}":{  
         "get":{  
            "tags":[  
               "fish"
            ],
            "summary":"Fetch additional information about fish by name",
            "operationId":"fetchFishUsingGET",
            "consumes":[  
               "application/json"
            ],
            "produces":[  
               "application/json"
            ],
            "parameters":[  
               {  
                  "name":"name",
                  "in":"path",
                  "description":"Name of the fish",
                  "required":true,
                  "type":"string"
               }
            ],
            "responses":{  
               "200":{  
                  "description":"Information about fish",
                  "schema":{  
                     "$ref":"#/definitions/Fish"
                  }
               },
               "404":{  
                  "description":"No information about fish with such name"
               }
            }
         }
      },
      "/fish/{name}/equipment":{  
         "get":{  
            "tags":[  
               "fish"
            ],
            "summary":"Fetch additional information about best equipment configuration for catching a given fish",
            "operationId":"fetchBestEquipmentUsingGET",
            "consumes":[  
               "application/json"
            ],
            "produces":[  
               "application/json"
            ],
            "parameters":[  
               {  
                  "name":"name",
                  "in":"path",
                  "description":"Name of the fish",
                  "required":true,
                  "type":"string"
               }
            ],
            "responses":{  
               "200":{  
                  "description":"Best equipment configuration for catching a fish",
                  "schema":{  
                     "$ref":"#/definitions/Equipment"
                  }
               },
               "404":{  
                  "description":"No information about fish with such name"
               }
            }
         }
      },
      "/fishery":{  
         "get":{  
            "tags":[  
               "fishery"
            ],
            "summary":"Fetch fisheries by country",
            "operationId":"fetchFisheriesUsingGET",
            "consumes":[  
               "application/json"
            ],
            "produces":[  
               "application/json"
            ],
            "parameters":[  
               {  
                  "name":"countryCode",
                  "in":"query",
                  "description":"Country code ISO 3166-1 alpha-2",
                  "required":true,
                  "type":"string"
               }
            ],
            "responses":{  
               "200":{  
                  "description":"List of fisheries in given country",
                  "schema":{  
                     "type":"array",
                     "items":{  
                        "$ref":"#/definitions/Fishery"
                     }
                  }
               },
               "204":{  
                  "description":"No data about fisheries in this country",
                  "schema":{  
                     "type":"array",
                     "items":{  
                        "$ref":"#/definitions/Fishery"
                     }
                  }
               },
               "404":{  
                  "description":"Country not found"
               }
            }
         }
      },
      "/fishery/forecast":{  
         "get":{  
            "tags":[  
               "fishery"
            ],
            "summary":"Fetch information about fishery hourly forecast by coordinates",
            "operationId":"fetchFisheryForecastUsingGET",
            "consumes":[  
               "application/json"
            ],
            "produces":[  
               "application/json"
            ],
            "parameters":[  
               {  
                  "name":"lat",
                  "in":"query",
                  "description":"Fishery latitude coordinate",
                  "required":true,
                  "type":"number",
                  "format":"double"
               },
               {  
                  "name":"lng",
                  "in":"query",
                  "description":"Fishery longtitude coordinate",
                  "required":true,
                  "type":"number",
                  "format":"double"
               },
               {  
                  "name":"time",
                  "in":"query",
                  "description":"Forecast epoch seconds UTC",
                  "required":false,
                  "type":"integer",
                  "default":0,
                  "format":"int64"
               },
               {  
                  "name":"range",
                  "in":"query",
                  "description":"Total forecast hours",
                  "required":false,
                  "type":"integer",
                  "default":1,
                  "maximum":24.0,
                  "minimum":1.0,
                  "format":"int32"
               }
            ],
            "responses":{  
               "200":{  
                  "description":"Information about fishery weather forecast",
                  "schema":{  
                     "type":"array",
                     "items":{  
                        "$ref":"#/definitions/Weather"
                     }
                  }
               },
               "404":{  
                  "description":"Weather forecast not found for given time"
               },
               "206":{  
                  "description":"Information about fishery weather forecast limited to 24 entries",
                  "schema":{  
                     "type":"array",
                     "items":{  
                        "$ref":"#/definitions/Weather"
                     }
                  }
               }
            }
         }
      },
      "/fishery/weather":{  
         "get":{  
            "tags":[  
               "fishery"
            ],
            "summary":"Fetch information about fishery current weather by coordinates",
            "operationId":"fetchFisheryWeatherUsingGET",
            "consumes":[  
               "application/json"
            ],
            "produces":[  
               "application/json"
            ],
            "parameters":[  
               {  
                  "name":"lat",
                  "in":"query",
                  "description":"Fishery latitude coordinate",
                  "required":true,
                  "type":"number",
                  "format":"double"
               },
               {  
                  "name":"lng",
                  "in":"query",
                  "description":"Fishery longtitude coordinate",
                  "required":true,
                  "type":"number",
                  "format":"double"
               }
            ],
            "responses":{  
               "200":{  
                  "description":"Information about current fishery weather",
                  "schema":{  
                     "$ref":"#/definitions/Weather"
                  }
               }
            }
         }
      }
   },
   "definitions":{  
      "Weather":{  
         "type":"object",
         "required":[  
            "T",
            "p",
            "phi",
            "time",
            "windAngle",
            "windSpeed"
         ],
         "properties":{  
            "T":{  
               "type":"number",
               "format":"double",
               "description":"Temperature [K]"
            },
            "beaufortNumber":{  
               "type":"integer",
               "format":"int32"
            },
            "p":{  
               "type":"number",
               "format":"double",
               "description":"Pressure [Pa]"
            },
            "phi":{  
               "type":"number",
               "format":"double",
               "description":"Relative humidity",
               "minimum":0.0,
               "maximum":1.0
            },
            "time":{  
               "type":"integer",
               "format":"int64",
               "description":"Time in epoch [s] UTC"
            },
            "windAngle":{  
               "type":"number",
               "format":"double",
               "description":"Wind angle [rad]"
            },
            "windDirection":{  
               "type":"string"
            },
            "windDirectionIndex":{  
               "type":"integer",
               "format":"int32"
            },
            "windSpeed":{  
               "type":"number",
               "format":"double",
               "description":"Wind speed [m/s]"
            }
         }
      },
      "Fishery":{  
         "type":"object",
         "properties":{  
            "coordinate":{  
               "$ref":"#/definitions/Coordinate"
            },
            "description":{  
               "type":"string"
            },
            "name":{  
               "type":"string"
            },
            "requirements":{  
               "type":"string"
            }
         },
         "description":"Basic information about fishery place"
      },
      "Equipment":{  
         "type":"object",
         "properties":{  
            "bait":{  
               "type":"string"
            },
            "fishingFloat":{  
               "type":"string"
            },
            "hook":{  
               "type":"string"
            },
            "line":{  
               "type":"string"
            },
            "lure":{  
               "type":"string"
            },
            "rod":{  
               "type":"string"
            }
         },
         "description":"Fisherman equipment"
      },
      "Coordinate":{  
         "type":"object",
         "properties":{  
            "lat":{  
               "type":"number",
               "format":"double"
            },
            "lng":{  
               "type":"number",
               "format":"double"
            }
         }
      },
      "Article":{  
         "type":"object",
         "properties":{  
            "author":{  
               "type":"string"
            },
            "description":{  
               "type":"string"
            },
            "title":{  
               "type":"string"
            }
         }
      },
      "Fish":{  
         "type":"object",
         "required":[  
            "name"
         ],
         "properties":{  
            "name":{  
               "type":"string",
               "example":"northern pike",
               "description":"Fish name"
            },
            "weight":{  
               "type":"number",
               "format":"float",
               "example":2.0,
               "description":"Average fish weight [kg]"
            }
         },
         "description":"Fish resource representation"
      },
      "Period":{  
         "type":"object",
         "required":[  
            "endDate",
            "startDate"
         ],
         "properties":{  
            "endDate":{  
               "type":"string",
               "example":"14/02",
               "description":"dd/MM"
            },
            "startDate":{  
               "type":"string",
               "example":"14/02",
               "description":"dd/MM"
            }
         },
         "description":"Simple period data in dd/MM format (start-end)"
      },
      "Protection":{  
         "type":"object",
         "properties":{  
            "length":{  
               "type":"number",
               "format":"float",
               "example":0.3,
               "description":"Fish protection length [m] (up to), zero if protection not based on length"
            },
            "period":{  
               "description":"Fish protection period [dd/MM-dd/MM], none if protection not based on period",
               "$ref":"#/definitions/Period"
            },
            "weight":{  
               "type":"number",
               "format":"float",
               "example":2.0,
               "description":"Fish protection weight [kg] (up to), zero if protection not based on weight"
            }
         },
         "description":"Protection information about fish in respect of period, weight, length or a combination of those."
      }
   }
}
```