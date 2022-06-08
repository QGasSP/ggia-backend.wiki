# Endpoints

* [`/api/v1/calculate/buildings`](#apiv1calculatebuildings)
* [`/api/v1/calculate/buildings/baseline`](#post-apiv1calculatebuildingsbaseline) -
  [`response`](#response-apiv1calculatebuildingsbaseline)
* [`/api/v1/calculate/buildings/settlements-and-policy`](#post-apiv1calculatebuildingssettlements-and-policy) -
  [`response`](#response-apiv1calculatebuildingssettlements-and-policy)

## /api/v1/calculate/buildings

Yearly projections for CO<sub>2</sub>e emissions from the energy use
in residential and commercial buildings by country

No GET or POST request directly possible on this only on sub endpoints.

If there are any questions about user inputs, please visit:

https://github.com/QGasSP/ggia-frontend/blob/main/buildings-inputs.md

### POST /api/v1/calculate/buildings/baseline
#### Request Body /api/v1/calculate/buildings/baseline

```json
{
    "country": "Austria",
    "year": 2023,
    "population": 15000,
    "baseline":{
        "residential": {
            "apartment": 1000, 
            "terraced": 1000, 
            "semiDetached": 1000, 
            "detached": 1000
        },
        "commercial": {
            "retail": 1000,
            "health": 1000, 
            "hospitality": 1000, 
            "offices": 1000,
            "industrial": 1000,
            "warehouses": 1000
        }
    }
}
```

_Note: this is just dummy data._

#### Response /api/v1/calculate/buildings/baseline

```json
{
  "status": "success",
  "data": {
    "residentialTable": {
      "apartment": {
        "electricity": 674.8,
        "gas": 504.8,
        "oil": 475.4,
        "coal": 0.0,
        "peat": 0.0,
        "wood": 0.0,
        "renewable": 0.0,
        "heat": 477.1
      },
      "terraced": {
        "electricity": 745.9,
        "gas": 557.9,
        "oil": 525.4,
        "coal": 0.0,
        "peat": 0.0,
        "wood": 0.0,
        "renewable": 0.0,
        "heat": 527.3
      },
      "semiDetached": {
        "electricity": 781.4,
        "gas": 584.5,
        "oil": 550.4,
        "coal": 0.0,
        "peat": 0.0,
        "wood": 0.0,
        "renewable": 0.0,
        "heat": 552.4
      },
      "detached": {
        "electricity": 1200.5,
        "gas": 898.0,
        "oil": 845.7,
        "coal": 0.0,
        "peat": 0.0,
        "wood": 0.0,
        "renewable": 0.0,
        "heat": 848.7
      }
    },
    "commercialTable": {
      "apartment": {
        "electricity": 121,
        "gas": 888,
        "oil": 967,
        "coal": 744,
        "peat": 447,
        "wood": 86,
        "renewable": 932,
        "heat": 320
      },
      "terraced": {
        "electricity": 876,
        "gas": 511,
        "oil": 531,
        "coal": 473,
        "peat": 533,
        "wood": 34,
        "renewable": 48,
        "heat": 335
      },
      "semiDetached": {
        "electricity": 391,
        "gas": 156,
        "oil": 970,
        "coal": 645,
        "peat": 362,
        "wood": 866,
        "renewable": 494,
        "heat": 879
      },
      "detached": {
        "electricity": 820,
        "gas": 748,
        "oil": 38,
        "coal": 531,
        "peat": 112,
        "wood": 244,
        "renewable": 867,
        "heat": 437
      },
      "retail": {
        "electricity": 618,
        "gas": 842,
        "oil": 267,
        "coal": 249,
        "peat": 799,
        "wood": 238,
        "renewable": 428,
        "heat": 677
      },
      "health": {
        "electricity": 26,
        "gas": 967,
        "oil": 730,
        "coal": 885,
        "peat": 874,
        "wood": 988,
        "renewable": 795,
        "heat": 462
      },
      "hospitality": {
        "electricity": 224,
        "gas": 882,
        "oil": 14,
        "coal": 973,
        "peat": 41,
        "wood": 614,
        "renewable": 849,
        "heat": 566
      },
      "offices": {
        "electricity": 667,
        "gas": 840,
        "oil": 796,
        "coal": 451,
        "peat": 324,
        "wood": 39,
        "renewable": 642,
        "heat": 426
      },
      "industrial": {
        "electricity": 544,
        "gas": 901,
        "oil": 618,
        "coal": 760,
        "peat": 156,
        "wood": 132,
        "renewable": 14,
        "heat": 634
      },
      "warehouses": {
        "electricity": 434,
        "gas": 508,
        "oil": 584,
        "coal": 588,
        "peat": 741,
        "wood": 596,
        "renewable": 370,
        "heat": 900
      }
    },
    "baseline": {
      "2023": {
        "apartment": 610,
        "terraced": 659,
        "semiDetached": 781,
        "detached": 483,
        "retail": 625,
        "health": 754,
        "hospitality": 219,
        "offices": 704,
        "industrial": 490,
        "warehouses": 386
      },
      "2024": {
        "apartment": 997,
        "terraced": 30,
        "semiDetached": 334,
        "detached": 365,
        "retail": 431,
        "health": 858,
        "hospitality": 979,
        "offices": 335,
        "industrial": 725,
        "warehouses": 170
      },
      "2025": {
        "apartment": 209,
        "terraced": 307,
        "semiDetached": 207,
        "detached": 717,
        "retail": 455,
        "health": 776,
        "hospitality": 889,
        "offices": 345,
        "industrial": 326,
        "warehouses": 865
      },
      "2026": {
        "apartment": 447,
        "terraced": 628,
        "semiDetached": 122,
        "detached": 45,
        "retail": 155,
        "health": 259,
        "hospitality": 844,
        "offices": 814,
        "industrial": 71,
        "warehouses": 26
      },
      "2027": {
        "apartment": 50,
        "terraced": 304,
        "semiDetached": 74,
        "detached": 126,
        "retail": 130,
        "health": 133,
        "hospitality": 212,
        "offices": 619,
        "industrial": 647,
        "warehouses": 199
      },
      "2028": {
        "apartment": 681,
        "terraced": 512,
        "semiDetached": 701,
        "detached": 853,
        "retail": 554,
        "health": 53,
        "hospitality": 874,
        "offices": 186,
        "industrial": 939,
        "warehouses": 461
      },
      "2029": {
        "apartment": 627,
        "terraced": 129,
        "semiDetached": 795,
        "detached": 63,
        "retail": 353,
        "health": 636,
        "hospitality": 901,
        "offices": 209,
        "industrial": 940,
        "warehouses": 991
      },
      "2030": {
        "apartment": 941,
        "terraced": 683,
        "semiDetached": 371,
        "detached": 228,
        "retail": 572,
        "health": 625,
        "hospitality": 640,
        "offices": 638,
        "industrial": 649,
        "warehouses": 810
      },
      "2031": {
        "apartment": 541,
        "terraced": 189,
        "semiDetached": 129,
        "detached": 509,
        "retail": 768,
        "health": 520,
        "hospitality": 699,
        "offices": 107,
        "industrial": 854,
        "warehouses": 293
      },
      "2032": {
        "apartment": 652,
        "terraced": 363,
        "semiDetached": 458,
        "detached": 431,
        "retail": 473,
        "health": 341,
        "hospitality": 773,
        "offices": 645,
        "industrial": 734,
        "warehouses": 545
      },
      "2033": {
        "apartment": 275,
        "terraced": 161,
        "semiDetached": 907,
        "detached": 622,
        "retail": 267,
        "health": 883,
        "hospitality": 911,
        "offices": 465,
        "industrial": 976,
        "warehouses": 899
      },
      "2034": {
        "apartment": 782,
        "terraced": 670,
        "semiDetached": 497,
        "detached": 388,
        "retail": 723,
        "health": 189,
        "hospitality": 308,
        "offices": 124,
        "industrial": 476,
        "warehouses": 726
      },
      "2035": {
        "apartment": 353,
        "terraced": 967,
        "semiDetached": 437,
        "detached": 345,
        "retail": 870,
        "health": 593,
        "hospitality": 812,
        "offices": 372,
        "industrial": 902,
        "warehouses": 676
      },
      "2036": {
        "apartment": 51,
        "terraced": 453,
        "semiDetached": 527,
        "detached": 749,
        "retail": 566,
        "health": 961,
        "hospitality": 580,
        "offices": 311,
        "industrial": 223,
        "warehouses": 658
      },
      "2037": {
        "apartment": 291,
        "terraced": 459,
        "semiDetached": 220,
        "detached": 801,
        "retail": 613,
        "health": 660,
        "hospitality": 798,
        "offices": 872,
        "industrial": 343,
        "warehouses": 84
      },
      "2038": {
        "apartment": 295,
        "terraced": 22,
        "semiDetached": 439,
        "detached": 508,
        "retail": 374,
        "health": 716,
        "hospitality": 554,
        "offices": 796,
        "industrial": 27,
        "warehouses": 57
      },
      "2039": {
        "apartment": 647,
        "terraced": 382,
        "semiDetached": 318,
        "detached": 24,
        "retail": 331,
        "health": 265,
        "hospitality": 391,
        "offices": 481,
        "industrial": 543,
        "warehouses": 579
      },
      "2040": {
        "apartment": 122,
        "terraced": 541,
        "semiDetached": 165,
        "detached": 161,
        "retail": 239,
        "health": 660,
        "hospitality": 739,
        "offices": 425,
        "industrial": 559,
        "warehouses": 421
      },
      "2041": {
        "apartment": 895,
        "terraced": 591,
        "semiDetached": 306,
        "detached": 248,
        "retail": 822,
        "health": 587,
        "hospitality": 608,
        "offices": 344,
        "industrial": 593,
        "warehouses": 150
      },
      "2042": {
        "apartment": 270,
        "terraced": 204,
        "semiDetached": 874,
        "detached": 526,
        "retail": 216,
        "health": 360,
        "hospitality": 490,
        "offices": 146,
        "industrial": 632,
        "warehouses": 703
      },
      "2043": {
        "apartment": 34,
        "terraced": 526,
        "semiDetached": 758,
        "detached": 262,
        "retail": 165,
        "health": 968,
        "hospitality": 892,
        "offices": 688,
        "industrial": 970,
        "warehouses": 337
      },
      "2044": {
        "apartment": 408,
        "terraced": 496,
        "semiDetached": 524,
        "detached": 819,
        "retail": 671,
        "health": 286,
        "hospitality": 116,
        "offices": 372,
        "industrial": 396,
        "warehouses": 93
      },
      "2045": {
        "apartment": 995,
        "terraced": 811,
        "semiDetached": 923,
        "detached": 540,
        "retail": 728,
        "health": 81,
        "hospitality": 882,
        "offices": 332,
        "industrial": 2,
        "warehouses": 769
      },
      "2046": {
        "apartment": 284,
        "terraced": 421,
        "semiDetached": 890,
        "detached": 166,
        "retail": 335,
        "health": 279,
        "hospitality": 892,
        "offices": 101,
        "industrial": 260,
        "warehouses": 498
      },
      "2047": {
        "apartment": 628,
        "terraced": 33,
        "semiDetached": 723,
        "detached": 815,
        "retail": 57,
        "health": 606,
        "hospitality": 876,
        "offices": 111,
        "industrial": 546,
        "warehouses": 614
      },
      "2048": {
        "apartment": 381,
        "terraced": 508,
        "semiDetached": 874,
        "detached": 233,
        "retail": 26,
        "health": 97,
        "hospitality": 694,
        "offices": 106,
        "industrial": 232,
        "warehouses": 566
      },
      "2049": {
        "apartment": 458,
        "terraced": 881,
        "semiDetached": 86,
        "detached": 757,
        "retail": 873,
        "health": 572,
        "hospitality": 975,
        "offices": 810,
        "industrial": 956,
        "warehouses": 239
      },
      "2050": {
        "apartment": 508,
        "terraced": 532,
        "semiDetached": 922,
        "detached": 856,
        "retail": 985,
        "health": 920,
        "hospitality": 77,
        "offices": 656,
        "industrial": 869,
        "warehouses": 238
      }
    }
  }
}
```

_Note: this is just dummy data._

### POST /api/v1/calculate/buildings/settlements-and-policy
#### Request Body /api/v1/calculate/buildings/settlements-and-policy

```json
{
    "country": "Poland",
    "year": 2023,
    "population": 15000,
    "baseline": {
        "residential": {
            "apartment": 1000, 
            "terraced": 1000, 
            "semiDetached": 1000, 
            "detached": 1000
        },
        "commercial": {
            "retail": 1000, 
            "health": 1000, 
            "hospitality": 1000, 
            "offices": 1000,
            "industrial": 1000,
            "warehouses": 1000
        }
    },
    "construction": {
        "residential": {
            "apartment": {
                "numberOfUnits": 1,
                "startYear": 2025,
                "endYear": 2030,
                "renewableEnergyPercent": 0.1
            },
            "terraced": {
                "numberOfUnits": 1,
                "startYear": 2025,
                "endYear": 2030,
                "renewableEnergyPercent": 0.1
            },
            "semiDetached": {
                "numberOfUnits": 1,
                "startYear": 2025,
                "endYear": 2030,
                "renewableEnergyPercent": 0.1
            },
            "detached": {
                "numberOfUnits": 1,
                "startYear": 2025,
                "endYear": 2030,
                "renewableEnergyPercent": 0.1
            }
        },
        "commercial": {
            "retail": {
                "floorArea": 1000,
                "startYear": 2025,
                "endYear": 2030,
                "renewableEnergyPercent": 0.1
            },
            "health": {
                "floorArea": 1000,
                "startYear": 2025,
                "endYear": 2030,
                "renewableEnergyPercent": 0.1
            },
            "hospitality": {
                "floorArea": 1000,
                "startYear": 2025,
                "endYear": 2030,
                "renewableEnergyPercent": 0.1
            },
            "offices": {
                "floorArea": 1000,
                "startYear": 2025,
                "endYear": 2030,
                "renewableEnergyPercent": 0.1
            },
            "industrial": {
                "floorArea": 1000,
                "startYear": 2025,
                "endYear": 2030,
                "renewableEnergyPercent": 0.1
            },
            "warehouses": {
                "floorArea": 1000,
                "startYear": 2025,
                "endYear": 2030,
                "renewableEnergyPercent": 0.1
            }
        }
    },
    "densification": {
        "residential": {
            "apartment": {
                "numberOfExistingUnits": 100,
                "densificationRate": 0.5,
                "startYear": 2025,
                "endYear": 2030,
                "renewableEnergyPercent": 0.2
            },
            "terraced": {
                "numberOfExistingUnits": 100,
                "densificationRate": 0.5,
                "startYear": 2025,
                "endYear": 2030,
                "renewableEnergyPercent": 0.2
            },
            "semiDetached": {
                "numberOfExistingUnits": 100,
                "densificationRate": 0.5,
                "startYear": 2025,
                "endYear": 2030,
                "renewableEnergyPercent": 0.2
            },
            "detached": {
                "numberOfExistingUnits": 100,
                "densificationRate": 0.5,
                "startYear": 2025,
                "endYear": 2030,
                "renewableEnergyPercent": 0.2
            }
        },
        "commercial": {
            "retail": {
                "floorArea": 15000,
                "densificationRate": 0.5,
                "startYear": 2025,
                "endYear": 2030,
                "renewableEnergyPercent": 0.2
            },
            "health": {
                "floorArea": 15000,
                "densificationRate": 0.5,
                "startYear": 2025,
                "endYear": 2030,
                "renewableEnergyPercent": 0.2
            },
            "hospitality": {
                "floorArea": 15000,
                "densificationRate": 0.5,
                "startYear": 2025,
                "endYear": 2030,
                "renewableEnergyPercent": 0.2
            },
            "offices": {
                "floorArea": 15000,
                "densificationRate": 0.5,
                "startYear": 2025,
                "endYear": 2030,
                "renewableEnergyPercent": 0.2
            },
            "industrial": {
                "floorArea": 15000,
                "densificationRate": 0.5,
                "startYear": 2025,
                "endYear": 2030,
                "renewableEnergyPercent": 0.2
            },
            "warehouses": {
                "floorArea": 15000,
                "densificationRate": 0.5,
                "startYear": 2025,
                "endYear": 2030,
                "renewableEnergyPercent": 0.2
            }
        }
    },
    "policyQuantification": {
        "residentialRetrofit": {
            "retrofit1": {
                "unitType": "apartment",
                "numberOfUnits": 13,
                "energyUseBefore": "D",
                "energyUseAfter": "A",
                "renewableEnergyPercent": 0.1,
                "startYear": 2025,
                "endYear": 2030
            },
            "retrofit2": {
                "unitType": "apartment",
                "numberOfUnits": 13,
                "energyUseBefore": "D",
                "energyUseAfter": "A",
                "renewableEnergyPercent": 0.1,
                "startYear": 2025,
                "endYear": 2030                
            },
            "retrofit3": {
                "unitType": "apartment",
                "numberOfUnits": 13,
                "energyUseBefore": "D",
                "energyUseAfter": "A",
                "renewableEnergyPercent": 0.1,
                "startYear": 2025,
                "endYear": 2030                
            },
            "retrofit4": {
                "unitType": "apartment",
                "numberOfUnits": 13,
                "energyUseBefore": "D",
                "energyUseAfter": "A",
                "renewableEnergyPercent": 0.1,
                "startYear": 2025,
                "endYear": 2030                
            },
            "retrofit5": {
                "unitType": "apartment",
                "numberOfUnits": 13,
                "energyUseBefore": "D",
                "energyUseAfter": "A",
                "renewableEnergyPercent": 0.1,
                "startYear": 2025,
                "endYear": 2030                
            },
            "retrofit6": {
                "unitType": "apartment",
                "numberOfUnits": 13,
                "energyUseBefore": "D",
                "energyUseAfter": "A",
                "renewableEnergyPercent": 0.1,
                "startYear": 2025,
                "endYear": 2030            
            }
        },
        "commercialRetrofit": {
            "retrofit1": {
                "buildingType": "retail",
                "totalFloorArea": 1300,
                "energyDemandReductionPercent": 13,
                "renewableEnergyPercent": 0.1,
                "startYear": 2025,
                "endYear": 2030
            },
            "retrofit2": {
                "buildingType": "retail",
                "totalFloorArea": 1300,
                "energyDemandReductionPercent": 13,
                "renewableEnergyPercent": 0.1,
                "startYear": 2025,
                "endYear": 2030
            },
            "retrofit3": {
                "buildingType": "retail",
                "totalFloorArea": 1300,
                "energyDemandReductionPercent": 13,
                "renewableEnergyPercent": 0.1,
                "startYear": 2025,
                "endYear": 2030
            },
            "retrofit4": {
                "buildingType": "retail",
                "totalFloorArea": 1300,
                "energyDemandReductionPercent": 13,
                "renewableEnergyPercent": 0.1,
                "startYear": 2025,
                "endYear": 2030
            },
            "retrofit5": {
                "buildingType": "retail",
                "totalFloorArea": 1300,
                "energyDemandReductionPercent": 13,
                "renewableEnergyPercent": 0.1,
                "startYear": 2025,
                "endYear": 2030
            },
            "retrofit6": {
                "buildingType": "retail",
                "totalFloorArea": 1300,
                "energyDemandReductionPercent": 13,
                "renewableEnergyPercent": 0.1,
                "startYear": 2025,
                "endYear": 2030
            }
        }
    }
}
```

_Note: this is just dummy data._

#### Response /api/v1/calculate/buildings/settlements-and-policy

```json
{
  "status": "success",
  "data": {
    "settlementsTable": {
      "apartment": {
        "electricity": 1238.0,
        "gas": 450.0,
        "oil": 103.6,
        "coal": 1445.7,
        "peat": 0.0,
        "wood": 0.0,
        "renewable": 0.0,
        "heat": 866.3
      },
      "terraced": {
        "electricity": 1368.3,
        "gas": 497.3,
        "oil": 114.5,
        "coal": 1597.9,
        "peat": 0.0,
        "wood": 0.0,
        "renewable": 0.0,
        "heat": 957.5
      },
      "semiDetached": {
        "electricity": 1433.5,
        "gas": 521.0,
        "oil": 119.9,
        "coal": 1674.0,
        "peat": 0.0,
        "wood": 0.0,
        "renewable": 0.0,
        "heat": 1003.1
      },
      "detached": {
        "electricity": 2202.4,
        "gas": 800.5,
        "oil": 184.3,
        "coal": 2571.9,
        "peat": 0.0,
        "wood": 0.0,
        "renewable": 0.0,
        "heat": 1541.1
      }
    },
    "policyTable": {
      "retail": {
        "electricity": 0.0,
        "gas": 0.0,
        "oil": 0.0,
        "coal": 0.0,
        "peat": 0.0,
        "wood": 0.0,
        "renewable": 0.0,
        "heat": 0.0
      },
      "health": {
        "electricity": 0.0,
        "gas": 0.0,
        "oil": 0.0,
        "coal": 0.0,
        "peat": 0.0,
        "wood": 0.0,
        "renewable": 0.0,
        "heat": 0.0
      },
      "hospitality": {
        "electricity": 0.0,
        "gas": 0.0,
        "oil": 0.0,
        "coal": 0.0,
        "peat": 0.0,
        "wood": 0.0,
        "renewable": 0.0,
        "heat": 0.0
      },
      "offices": {
        "electricity": 0.0,
        "gas": 0.0,
        "oil": 0.0,
        "coal": 0.0,
        "peat": 0.0,
        "wood": 0.0,
        "renewable": 0.0,
        "heat": 0.0
      },
      "industrial": {
        "electricity": 0.0,
        "gas": 0.0,
        "oil": 0.0,
        "coal": 0.0,
        "peat": 0.0,
        "wood": 0.0,
        "renewable": 0.0,
        "heat": 0.0
      },
      "warehouses": {
        "electricity": 0.0,
        "gas": 0.0,
        "oil": 0.0,
        "coal": 0.0,
        "peat": 0.0,
        "wood": 0.0,
        "renewable": 0.0,
        "heat": 0.0
      }
    },
    "graph": {
      "2023": {
        "baseline": 20690.8,
        "apartment": 4103.6,
        "terraced": 4535.5,
        "semiDetached": 4751.5,
        "detached": 7300.200000000001,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2024": {
        "baseline": 20591.1,
        "apartment": 4083.8,
        "terraced": 4513.7,
        "semiDetached": 4728.6,
        "detached": 7265.0,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2025": {
        "baseline": 20492.8,
        "apartment": 4073.9808,
        "terraced": 4502.3794,
        "semiDetached": 4716.7784,
        "detached": 7246.767,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2026": {
        "baseline": 20396.399999999998,
        "apartment": 4064.162,
        "terraced": 4491.2594,
        "semiDetached": 4705.1574,
        "detached": 7229.0344000000005,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2027": {
        "baseline": 20300.6,
        "apartment": 4054.4433999999997,
        "terraced": 4480.1396,
        "semiDetached": 4693.6364,
        "detached": 7211.1026,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2028": {
        "baseline": 20207.3,
        "apartment": 4044.9254,
        "terraced": 4469.5198,
        "semiDetached": 4682.3162,
        "detached": 7193.8712,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2029": {
        "baseline": 20114.8,
        "apartment": 4035.5076,
        "terraced": 4458.8008,
        "semiDetached": 4670.9962000000005,
        "detached": 7176.440600000001,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2030": {
        "baseline": 20024.7,
        "apartment": 4026.2902,
        "terraced": 4448.282200000001,
        "semiDetached": 4660.0766,
        "detached": 7159.9102,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2031": {
        "baseline": 19600.5,
        "apartment": 3939.8947999999996,
        "terraced": 4352.787200000001,
        "semiDetached": 4560.0818,
        "detached": 7006.118399999999,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2032": {
        "baseline": 19209.4,
        "apartment": 3860.0992,
        "terraced": 4264.7918,
        "semiDetached": 4467.8866,
        "detached": 6864.4258,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2033": {
        "baseline": 18847.7,
        "apartment": 3786.4032,
        "terraced": 4183.396000000001,
        "semiDetached": 4382.4912,
        "detached": 6733.4326,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2034": {
        "baseline": 18512.7,
        "apartment": 3718.1068,
        "terraced": 4108.0,
        "semiDetached": 4303.4954,
        "detached": 6612.039000000001,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2035": {
        "baseline": 18204.4,
        "apartment": 3655.2103999999995,
        "terraced": 4038.6036,
        "semiDetached": 4230.7992,
        "detached": 6500.245,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2036": {
        "baseline": 17918.9,
        "apartment": 3597.1133999999997,
        "terraced": 3974.3070000000002,
        "semiDetached": 4163.4028,
        "detached": 6396.850399999999,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2037": {
        "baseline": 17655.3,
        "apartment": 3543.3164,
        "terraced": 3914.9102,
        "semiDetached": 4101.3060000000005,
        "detached": 6301.3554,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2038": {
        "baseline": 17411.1,
        "apartment": 3493.619,
        "terraced": 3860.013,
        "semiDetached": 4043.709,
        "detached": 6212.860000000001,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2039": {
        "baseline": 17186.3,
        "apartment": 3447.7216,
        "terraced": 3809.3158,
        "semiDetached": 3990.7118,
        "detached": 6131.3644,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2040": {
        "baseline": 16977.8,
        "apartment": 3405.2237999999998,
        "terraced": 3762.4182,
        "semiDetached": 3941.5144,
        "detached": 6055.868399999999,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2041": {
        "baseline": 16785.7,
        "apartment": 3366.026,
        "terraced": 3719.1205999999997,
        "semiDetached": 3896.2168,
        "detached": 5986.272,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2042": {
        "baseline": 16608.1,
        "apartment": 3329.828,
        "terraced": 3679.2226,
        "semiDetached": 3854.3190000000004,
        "detached": 5921.8754,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2043": {
        "baseline": 16444.2,
        "apartment": 3296.4298,
        "terraced": 3642.2246,
        "semiDetached": 3815.7210000000005,
        "detached": 5862.4786,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2044": {
        "baseline": 16292.400000000001,
        "apartment": 3265.5314,
        "terraced": 3608.1264,
        "semiDetached": 3779.8230000000003,
        "detached": 5807.481400000001,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2045": {
        "baseline": 16152.1,
        "apartment": 3236.9329999999995,
        "terraced": 3576.528,
        "semiDetached": 3746.8246,
        "detached": 5756.5842,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2046": {
        "baseline": 16023.1,
        "apartment": 3210.6344,
        "terraced": 3547.4296,
        "semiDetached": 3716.4262,
        "detached": 5709.8866,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2047": {
        "baseline": 15903.1,
        "apartment": 3186.1357999999996,
        "terraced": 3520.431,
        "semiDetached": 3688.0278,
        "detached": 5666.4888,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2048": {
        "baseline": 15792.7,
        "apartment": 3163.637,
        "terraced": 3495.6322,
        "semiDetached": 3662.0292,
        "detached": 5626.3910000000005,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2049": {
        "baseline": 15690.5,
        "apartment": 3142.8379999999997,
        "terraced": 3472.6334,
        "semiDetached": 3637.9304,
        "detached": 5589.393,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      },
      "2050": {
        "baseline": 15596.5,
        "apartment": 3123.6392,
        "terraced": 3451.4346,
        "semiDetached": 3615.7316,
        "detached": 5555.294800000001,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.0,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0
      }
    }
  }
}
```

_Note: this is just dummy data._
