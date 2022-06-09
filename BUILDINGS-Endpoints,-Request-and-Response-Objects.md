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
        },
        "buildingChanges": {
            "retrofit1": {
                "fromType": "retail",
                "toType": "retail",
                "totalFloorArea": 1300,
                "fromConversionsImplemented": 2023,
                "toConversionsImplemented": 2043
            },
            "retrofit2": {
                "fromType": "retail",
                "toType": "retail",
                "totalFloorArea": 1300,
                "fromConversionsImplemented": 2023,
                "toConversionsImplemented": 2043
            },
            "retrofit3": {
                "fromType": "retail",
                "toType": "retail",
                "totalFloorArea": 1300,
                "fromConversionsImplemented": 2023,
                "toConversionsImplemented": 2043
            },
            "retrofit4": {
                "fromType": "retail",
                "toType": "retail",
                "totalFloorArea": 1300,
                "fromConversionsImplemented": 2023,
                "toConversionsImplemented": 2043
            },
            "retrofit5": {
                "fromType": "retail",
                "toType": "retail",
                "totalFloorArea": 1300,
                "fromConversionsImplemented": 2023,
                "toConversionsImplemented": 2043
            },
            "retrofit6": {
                "fromType": "retail",
                "toType": "retail",
                "totalFloorArea": 1300,
                "fromConversionsImplemented": 2023,
                "toConversionsImplemented": 2043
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
        "electricity": 0.1,
        "gas": 0.0,
        "oil": 0.0,
        "coal": 0.0,
        "peat": 0.0,
        "wood": 0.0,
        "renewable": 0.0,
        "heat": 0.1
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
        "baseline": 10750.4,
        "apartment": 2132.1,
        "terraced": 2356.5,
        "semiDetached": 2468.7000000000003,
        "detached": 3792.8999999999996,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.2,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0,
        "total": 10750.400000000001
      },
      "2024": {
        "baseline": 10515.6,
        "apartment": 2093.5,
        "terraced": 2302.8999999999996,
        "semiDetached": 2412.5,
        "detached": 3706.5,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.2,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.0,
        "total": 10515.6
      },
      "2025": {
        "baseline": 10281.9,
        "apartment": 2059.092,
        "terraced": 2253.7914,
        "semiDetached": 2361.091,
        "detached": 3627.3862000000004,
        "retail": 0.0,
        "health": 0.0,
        "hospitality": 0.3996,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.1996,
        "total": 10301.959800000002
      },
      "2026": {
        "baseline": 10057.9,
        "apartment": 2024.4844,
        "terraced": 2207.0832,
        "semiDetached": 2312.1824,
        "detached": 3552.4727999999996,
        "retail": 0.0,
        "health": 0.1996,
        "hospitality": 0.699,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.1996,
        "total": 10097.321
      },
      "2027": {
        "baseline": 9834.9,
        "apartment": 1990.1763999999998,
        "terraced": 2160.7748,
        "semiDetached": 2263.6736,
        "detached": 3477.8594000000003,
        "retail": 0.0,
        "health": 0.1996,
        "hospitality": 0.9984,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.3992,
        "total": 9894.0814
      },
      "2028": {
        "baseline": 9622.8,
        "apartment": 1956.568,
        "terraced": 2117.2666,
        "semiDetached": 2217.9651999999996,
        "detached": 3407.5464,
        "retail": 0.0,
        "health": 0.2994,
        "hospitality": 1.3978000000000002,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.499,
        "total": 9701.5424
      },
      "2029": {
        "baseline": 9411.4,
        "apartment": 1923.1594,
        "terraced": 2073.7584,
        "semiDetached": 2172.5566,
        "detached": 3337.7332000000006,
        "retail": 0.0,
        "health": 0.3992,
        "hospitality": 1.6972,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.5988,
        "total": 9509.902800000002
      },
      "2030": {
        "baseline": 9201.199999999999,
        "apartment": 1889.7509999999997,
        "terraced": 2030.5506,
        "semiDetached": 2127.1482,
        "detached": 3268.2204,
        "retail": 0.0,
        "health": 0.499,
        "hospitality": 1.8968,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.6986,
        "total": 9318.7646
      },
      "2031": {
        "baseline": 8965.4,
        "apartment": 1853.1498,
        "terraced": 1975.8512,
        "semiDetached": 2069.949,
        "detached": 3180.3214000000003,
        "retail": 0.0,
        "health": 0.499,
        "hospitality": 1.8968,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.6986,
        "total": 9082.365800000001
      },
      "2032": {
        "baseline": 8734.7,
        "apartment": 1817.5486,
        "terraced": 1922.352,
        "semiDetached": 2013.9496000000001,
        "detached": 3094.0226,
        "retail": 0.0,
        "health": 0.499,
        "hospitality": 1.8968,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.6986,
        "total": 8850.9672
      },
      "2033": {
        "baseline": 8505.699999999999,
        "apartment": 1780.7474,
        "terraced": 1869.6526,
        "semiDetached": 1958.5504,
        "detached": 3009.3236,
        "retail": 0.0,
        "health": 0.499,
        "hospitality": 1.8968,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.6986,
        "total": 8621.3684
      },
      "2034": {
        "baseline": 8289.5,
        "apartment": 1744.3464,
        "terraced": 1820.3532,
        "semiDetached": 1906.951,
        "detached": 2929.7248,
        "retail": 0.0,
        "health": 0.499,
        "hospitality": 1.8968,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.6986,
        "total": 8404.4698
      },
      "2035": {
        "baseline": 8074.1,
        "apartment": 1706.7453999999998,
        "terraced": 1771.4539999999997,
        "semiDetached": 1855.7518,
        "detached": 2851.2258,
        "retail": 0.0,
        "health": 0.499,
        "hospitality": 1.8968,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.6986,
        "total": 8188.2714
      },
      "2036": {
        "baseline": 7863.700000000001,
        "apartment": 1670.0444000000002,
        "terraced": 1723.6546,
        "semiDetached": 1805.9524,
        "detached": 2774.5267999999996,
        "retail": 0.0,
        "health": 0.499,
        "hospitality": 1.7970000000000002,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.6986,
        "total": 7977.172799999999
      },
      "2037": {
        "baseline": 7662.700000000001,
        "apartment": 1632.7423999999999,
        "terraced": 1679.0552000000002,
        "semiDetached": 1758.953,
        "detached": 2702.3278,
        "retail": 0.0,
        "health": 0.499,
        "hospitality": 1.7970000000000002,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.5988,
        "total": 7775.9731999999985
      },
      "2038": {
        "baseline": 7464.7,
        "apartment": 1596.2404000000001,
        "terraced": 1634.8558,
        "semiDetached": 1712.6536,
        "detached": 2631.3286000000003,
        "retail": 0.0,
        "health": 0.499,
        "hospitality": 1.7970000000000002,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.5988,
        "total": 7577.973199999999
      },
      "2039": {
        "baseline": 7271.0,
        "apartment": 1560.2388,
        "terraced": 1591.5564,
        "semiDetached": 1667.3542000000002,
        "detached": 2561.9296,
        "retail": 0.0,
        "health": 0.499,
        "hospitality": 1.7970000000000002,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.5988,
        "total": 7383.973799999999
      },
      "2040": {
        "baseline": 7085.0,
        "apartment": 1523.1370000000002,
        "terraced": 1550.8568,
        "semiDetached": 1624.7548,
        "detached": 2496.2306,
        "retail": 0.0,
        "health": 0.499,
        "hospitality": 1.7970000000000002,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.5988,
        "total": 7197.873999999999
      },
      "2041": {
        "baseline": 6908.199999999999,
        "apartment": 1492.1345999999999,
        "terraced": 1511.0574000000001,
        "semiDetached": 1583.0554000000002,
        "detached": 2432.1314,
        "retail": 0.0,
        "health": 0.499,
        "hospitality": 1.7970000000000002,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.5988,
        "total": 7021.2735999999995
      },
      "2042": {
        "baseline": 6732.0,
        "apartment": 1460.1322,
        "terraced": 1471.658,
        "semiDetached": 1541.756,
        "detached": 2368.8322,
        "retail": 0.0,
        "health": 0.499,
        "hospitality": 1.7970000000000002,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.5988,
        "total": 6845.273199999999
      },
      "2043": {
        "baseline": 6558.5,
        "apartment": 1427.7296,
        "terraced": 1433.2584000000002,
        "semiDetached": 1501.3566,
        "detached": 2306.933,
        "retail": 0.0,
        "health": 0.3992,
        "hospitality": 1.7970000000000002,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.5988,
        "total": 6672.0725999999995
      },
      "2044": {
        "baseline": 6392.4,
        "apartment": 1393.9274,
        "terraced": 1397.0589999999997,
        "semiDetached": 1463.557,
        "detached": 2248.734,
        "retail": 0.0,
        "health": 0.3992,
        "hospitality": 1.6972,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.5988,
        "total": 6505.972599999998
      },
      "2045": {
        "baseline": 6230.4,
        "apartment": 1361.7244,
        "terraced": 1361.7594,
        "semiDetached": 1426.5576,
        "detached": 2191.9346,
        "retail": 0.0,
        "health": 0.3992,
        "hospitality": 1.6972,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.5988,
        "total": 6344.6712
      },
      "2046": {
        "baseline": 6068.299999999999,
        "apartment": 1328.4212000000002,
        "terraced": 1326.76,
        "semiDetached": 1389.958,
        "detached": 2135.4354,
        "retail": 0.0,
        "health": 0.3992,
        "hospitality": 1.6972,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.5988,
        "total": 6183.269799999999
      },
      "2047": {
        "baseline": 5908.2,
        "apartment": 1294.2183999999997,
        "terraced": 1292.4604,
        "semiDetached": 1354.0586,
        "detached": 2080.2362,
        "retail": 0.0,
        "health": 0.3992,
        "hospitality": 1.6972,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.5988,
        "total": 6023.668799999999
      },
      "2048": {
        "baseline": 5755.1,
        "apartment": 1258.8156,
        "terraced": 1260.4608,
        "semiDetached": 1320.459,
        "detached": 2028.7369999999999,
        "retail": 0.0,
        "health": 0.3992,
        "hospitality": 1.6972,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.5988,
        "total": 5871.167599999999
      },
      "2049": {
        "baseline": 5603.6,
        "apartment": 1223.3120000000001,
        "terraced": 1228.9614,
        "semiDetached": 1287.4596000000001,
        "detached": 1978.1376,
        "retail": 0.0,
        "health": 0.3992,
        "hospitality": 1.6972,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.5988,
        "total": 5720.565799999999
      },
      "2050": {
        "baseline": 5452.5,
        "apartment": 1186.8085999999998,
        "terraced": 1197.8618,
        "semiDetached": 1254.96,
        "detached": 1928.0384,
        "retail": 0.0,
        "health": 0.3992,
        "hospitality": 1.6972,
        "offices": 0.0,
        "industrial": 0.0,
        "warehouses": 0.5988,
        "total": 5570.363999999999
      }
    }
  }
}
```

_Note: this is just dummy data._
