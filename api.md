# API v1.4.2
API provided in this version should be fully working. If something's wrong create an issue or contact the author. The following API description is in OpenAPI:
```json
{
   "swagger":"2.0",
   "info":{
      "description":"KnowledgeBase API allows to fetch information about products and services offered by the Fishery project from external sources (i.e. websites). This project is non-commercial, created in learning purposes.",
      "version":"1.4.2",
      "title":"FisheryKnowledgeBase API - The Fishery project 3rd module",
      "contact":{
         "name":"Damian Terlecki, T3r1jj@github",
         "url":"https://gitlab.com/T3r1jj/FisheryKnowledgeBase",
         "email":"t3r1jj@gmail.com"
      },
      "license":{
         "name":"Used components (licenses)",
         "url":"/license.html"
      }
   },
   "host":"localhost:8080",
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
            "summary":"Fetch articles requests with additional info.",
            "operationId":"fetchArticlesRequestsUsingGET",
            "consumes":[
               "application/json"
            ],
            "produces":[
               "application/json"
            ],
            "parameters":[
               {
                  "name":"token",
                  "in":"query",
                  "description":"API token",
                  "required":true,
                  "type":"integer",
                  "format":"int32"
               }
            ],
            "responses":{
               "200":{
                  "description":"List of articles requests with additional info.",
                  "schema":{
                     "type":"array",
                     "items":{
                        "$ref":"#/definitions/ArticlesRequest"
                     }
                  }
               },
               "403":{
                  "description":"Invalid token"
               }
            }
         }
      },
      "/article/request":{
         "post":{
            "tags":[
               "article"
            ],
            "summary":"Request articles scrap by tags. The request will queued and associated id will be returned. Refer to other resoruce for articles fetching.",
            "operationId":"requestArticlesUsingPOST",
            "consumes":[
               "application/json"
            ],
            "produces":[
               "*/*"
            ],
            "parameters":[
               {
                  "name":"tags",
                  "in":"query",
                  "description":"Tags",
                  "required":true,
                  "type":"array",
                  "items":{
                     "type":"string"
                  },
                  "collectionFormat":"multi"
               },
               {
                  "name":"token",
                  "in":"query",
                  "description":"API token",
                  "required":true,
                  "type":"integer",
                  "format":"int32"
               },
               {
                  "name":"quick",
                  "in":"query",
                  "description":"Is it a quick search? Quick search takes less than 15 minutes while slow lasts from 15 to 150 minutes depending on the connection speed.",
                  "required":true,
                  "type":"boolean",
                  "default":true,
                  "enum":[
                     "true",
                     "false"
                  ]
               },
               {
                  "name":"requiredTagsCount",
                  "in":"query",
                  "description":"Minimal number of tags required to be found in article",
                  "required":false,
                  "type":"integer",
                  "default":1,
                  "format":"int32"
               }
            ],
            "responses":{
               "200":{
                  "description":"Request id",
                  "schema":{
                     "type":"string"
                  }
               },
               "403":{
                  "description":"Invalid token"
               },
               "429":{
                  "description":"Too many requests pending"
               }
            }
         }
      },
      "/article/tags/{type}":{
         "get":{
            "tags":[
               "article"
            ],
            "summary":"Fetch rod tags that could be used when requesting articles",
            "operationId":"fetchTagsUsingGET",
            "consumes":[
               "application/json"
            ],
            "produces":[
               "application/json"
            ],
            "parameters":[
               {
                  "name":"type",
                  "in":"path",
                  "description":"Tags type",
                  "required":true,
                  "type":"string",
                  "default":"All",
                  "enum":[
                     "Rods",
                     "Reels",
                     "Lures",
                     "Accessories",
                     "Tackles",
                     "Fishing",
                     "All"
                  ]
               }
            ],
            "responses":{
               "200":{
                  "description":"List of tags",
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
      "/article/{id}":{
         "get":{
            "tags":[
               "article"
            ],
            "summary":"Fetch articles by assigned request id.",
            "operationId":"fetchArticlesUsingGET",
            "consumes":[
               "application/json"
            ],
            "produces":[
               "application/json"
            ],
            "parameters":[
               {
                  "name":"id",
                  "in":"path",
                  "description":"Id of articles request",
                  "required":true,
                  "type":"string"
               },
               {
                  "name":"token",
                  "in":"query",
                  "description":"API token",
                  "required":true,
                  "type":"integer",
                  "format":"int32"
               }
            ],
            "responses":{
               "200":{
                  "description":"List of found articles.",
                  "schema":{
                     "type":"array",
                     "items":{
                        "$ref":"#/definitions/Article"
                     }
                  }
               },
               "202":{
                  "description":"Pending search...",
                  "schema":{
                     "type":"array",
                     "items":{
                        "$ref":"#/definitions/Article"
                     }
                  }
               },
               "403":{
                  "description":"Invalid token"
               },
               "404":{
                  "description":"Request not found"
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
                  "description":"Fish names",
                  "schema":{
                     "type":"array",
                     "items":{
                        "$ref":"#/definitions/FishName"
                     }
                  }
               },
               "502":{
                  "description":"Error while connecting to upstream server, try again later"
               },
               "404":{
                  "description":"Wrong country code"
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
               },
               {
                  "name":"radius",
                  "in":"query",
                  "description":"Fishery radius in meters",
                  "required":true,
                  "type":"integer",
                  "format":"int32"
               }
            ],
            "responses":{
               "200":{
                  "description":"Fish can live at give coordinates",
                  "schema":{
                     "type":"boolean"
                  }
               },
               "502":{
                  "description":"Error while connecting to upstream server, try again later"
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
                  "description":"Scientific name of the fish",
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
                        "$ref":"#/definitions/FishImage"
                     }
                  }
               },
               "502":{
                  "description":"Error while connecting to upstream server, try again later"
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
            "operationId":"fetchFishProtectionUsingGET",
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
                  "description":"Scientific name of the fish",
                  "required":true,
                  "type":"string"
               }
            ],
            "responses":{
               "200":{
                  "description":"Information about fish protection",
                  "schema":{
                     "$ref":"#/definitions/FishProtection"
                  }
               },
               "502":{
                  "description":"Error while connecting to upstream server, try again later"
               },
               "404":{
                  "description":"Fish or protection not found"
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
               },
               {
                  "name":"common",
                  "in":"query",
                  "description":"Force search by common name",
                  "required":false,
                  "type":"boolean",
                  "default":false
               }
            ],
            "responses":{
               "200":{
                  "description":"Information about fish",
                  "schema":{
                     "$ref":"#/definitions/Fish"
                  }
               },
               "502":{
                  "description":"Error while connecting to upstream server, try again later"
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
               "502":{
                  "description":"Error while connecting to upstream server, try again later"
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
            "summary":"Fetch information about fishery hourly forecast by coordinates in next 5 days",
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
                  "description":"Forecast epoch seconds UTC, default = from now",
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
                  "default":3,
                  "maximum":24.0,
                  "minimum":3.0,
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
               "502":{
                  "description":"Error while connecting to upstream server, try again later"
               },
               "404":{
                  "description":"Weather forecast not found for given time"
               },
               "429":{
                  "description":"Too many requests per minute"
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
               },
               "502":{
                  "description":"Error while connecting to upstream server, try again later"
               },
               "429":{
                  "description":"Too many requests per minute"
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
               "type":"string",
               "example":"N",
               "description":"One of 16 directions starting from N clockwise"
            },
            "windDirectionIndex":{
               "type":"integer",
               "format":"int32",
               "example":0,
               "description":"One of 16 directions starting from N clockwise"
            },
            "windSpeed":{
               "type":"number",
               "format":"double",
               "description":"Wind speed [m/s]"
            }
         }
      },
      "ArticlesRequest":{
         "type":"object",
         "properties":{
            "estimatedTime":{
               "type":"integer",
               "format":"int64",
               "description":"Scrape/cleanup (remove) estimated time [epoch sec]"
            },
            "id":{
               "type":"string",
               "description":"Request id"
            },
            "quick":{
               "type":"boolean",
               "example":false,
               "description":"Quick <15 min or long <150 min search"
            },
            "requiredTagsCount":{
               "type":"integer",
               "format":"int32",
               "description":"Minimal amount of different requested tags that need to be in requested article"
            },
            "scraped":{
               "type":"boolean",
               "example":false,
               "description":"Is scraped or not yet"
            },
            "tags":{
               "type":"array",
               "description":"Tags for this request",
               "items":{
                  "type":"string"
               }
            },
            "time":{
               "type":"integer",
               "format":"int64",
               "description":"Request/scrape time [epoch sec]"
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
               "type":"string",
               "description":"Author or scraped site url"
            },
            "description":{
               "type":"string"
            },
            "empty":{
               "type":"boolean"
            },
            "image":{
               "type":"string",
               "description":"Image url"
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
            "biology":{
               "type":"string",
               "example":"Most abundant in nutrient-rich lakes and large to medium sized rivers and backwaters",
               "description":"Interesting information about biological aspects"
            },
            "description":{
               "type":"string",
               "example":"Magnificent perch",
               "description":"Fish description"
            },
            "length":{
               "type":"number",
               "format":"float",
               "example":0.2,
               "description":"Average fish length [m]"
            },
            "name":{
               "type":"string",
               "example":"northern pike",
               "description":"Fish name"
            },
            "sciName":{
               "type":"string",
               "example":"Perca fluviatilis",
               "description":"Fish scientific name"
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
      "FishProtection":{
         "type":"object",
         "properties":{
            "assessment":{
               "type":"string",
               "example":"A widespread species and not globally threatened.",
               "description":"Assessment"
            },
            "conservation":{
               "type":"string",
               "example":"To address the critical situation faced by Grauer’s Gorillas, NGOs are working with the government authorities to support protected areas and reinforce conservation programmes.",
               "description":"Conservation actions"
            },
            "copyright":{
               "type":"string",
               "example":"http://...",
               "description":"Copyright link"
            },
            "status":{
               "type":"string",
               "example":"Least Concern",
               "description":"Status"
            },
            "useAndTrade":{
               "type":"string",
               "example":"Gorillas are completely protected by national and international laws in all countries of their range, and it is, therefore, illegal to kill, capture or trade in live Gorillas or their body parts.",
               "description":"Use and trade"
            }
         },
         "description":"Protection information about fish in respect of period, weight, length or a combination of those."
      },
      "FishImage":{
         "type":"object",
         "required":[
            "author",
            "url"
         ],
         "properties":{
            "author":{
               "type":"string",
               "example":"Jan Nowak @ http://...",
               "description":"Copyright"
            },
            "url":{
               "type":"string",
               "example":"http://...",
               "description":"Fish url"
            }
         },
         "description":"FishImage resource representation"
      },
      "FishName":{
         "type":"object",
         "required":[
            "name"
         ],
         "properties":{
            "localName":{
               "type":"string",
               "example":"Okoń",
               "description":"Fish local name"
            },
            "name":{
               "type":"string",
               "example":"northern pike",
               "description":"Fish name"
            },
            "sciName":{
               "type":"string",
               "example":"Perca fluviatilis",
               "description":"Fish scientific name"
            }
         },
         "description":"FishName resource representation"
      }
   }
}
```