# Endpoints

* [`/api/v1/calculate/buildings`](#apiv1calculatebuildings)
* [`/api/v1/calculate/buildings/baseline`](#post-apiv1calculatebuildingsbaseline) -
  [`response`](#response-apiv1calculatebuildingsbaseline)
* [`/api/v1/calculate/buildings/settlements`](#post-apiv1calculatebuildingssettlements) -
  [`response`](#response-apiv1calculatebuildingssettlements)
* [`/api/v1/calculate/buildings/policy`](#post-apiv1calculatebuildingspolicy) - 
  [`response`](#response-apiv1calculatebuildingspolicy)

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

### POST /api/v1/calculate/buildings/settlements
#### Request Body /api/v1/calculate/buildings/settlements

```json
{
    "country": "Austria",
    "year": 2023,
    "population": 15000,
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
    }
}
```

_Note: this is just dummy data._

#### Response /api/v1/calculate/buildings/settlements

```json
{
  "status": "success",
  "data": {
    "2025": {
      "apartment": 314,
      "terraced": 335,
      "semiDetached": 819,
      "detached": 976,
      "retail": 95,
      "health": 873,
      "hospitality": 469,
      "offices": 602,
      "industrial": 351,
      "warehouses": 928
    },
    "2026": {
      "apartment": 981,
      "terraced": 793,
      "semiDetached": 19,
      "detached": 505,
      "retail": 722,
      "health": 983,
      "hospitality": 332,
      "offices": 842,
      "industrial": 147,
      "warehouses": 781
    },
    "2027": {
      "apartment": 27,
      "terraced": 908,
      "semiDetached": 363,
      "detached": 316,
      "retail": 984,
      "health": 428,
      "hospitality": 983,
      "offices": 672,
      "industrial": 599,
      "warehouses": 520
    },
    "2028": {
      "apartment": 273,
      "terraced": 687,
      "semiDetached": 236,
      "detached": 993,
      "retail": 90,
      "health": 240,
      "hospitality": 372,
      "offices": 261,
      "industrial": 357,
      "warehouses": 202
    },
    "2029": {
      "apartment": 773,
      "terraced": 346,
      "semiDetached": 955,
      "detached": 90,
      "retail": 540,
      "health": 987,
      "hospitality": 381,
      "offices": 969,
      "industrial": 48,
      "warehouses": 736
    },
    "2030": {
      "apartment": 677,
      "terraced": 693,
      "semiDetached": 784,
      "detached": 162,
      "retail": 302,
      "health": 651,
      "hospitality": 379,
      "offices": 712,
      "industrial": 661,
      "warehouses": 919
    },
    "2031": {
      "apartment": 332,
      "terraced": 727,
      "semiDetached": 718,
      "detached": 81,
      "retail": 194,
      "health": 456,
      "hospitality": 803,
      "offices": 545,
      "industrial": 70,
      "warehouses": 448
    },
    "2032": {
      "apartment": 164,
      "terraced": 901,
      "semiDetached": 222,
      "detached": 299,
      "retail": 584,
      "health": 231,
      "hospitality": 107,
      "offices": 774,
      "industrial": 969,
      "warehouses": 72
    },
    "2033": {
      "apartment": 44,
      "terraced": 438,
      "semiDetached": 104,
      "detached": 971,
      "retail": 282,
      "health": 663,
      "hospitality": 740,
      "offices": 717,
      "industrial": 831,
      "warehouses": 814
    },
    "2034": {
      "apartment": 870,
      "terraced": 189,
      "semiDetached": 30,
      "detached": 180,
      "retail": 124,
      "health": 896,
      "hospitality": 274,
      "offices": 960,
      "industrial": 231,
      "warehouses": 657
    },
    "2035": {
      "apartment": 459,
      "terraced": 696,
      "semiDetached": 109,
      "detached": 210,
      "retail": 435,
      "health": 15,
      "hospitality": 712,
      "offices": 47,
      "industrial": 412,
      "warehouses": 812
    },
    "2036": {
      "apartment": 646,
      "terraced": 19,
      "semiDetached": 520,
      "detached": 569,
      "retail": 277,
      "health": 191,
      "hospitality": 336,
      "offices": 857,
      "industrial": 829,
      "warehouses": 483
    },
    "2037": {
      "apartment": 733,
      "terraced": 460,
      "semiDetached": 693,
      "detached": 985,
      "retail": 630,
      "health": 539,
      "hospitality": 72,
      "offices": 265,
      "industrial": 124,
      "warehouses": 3
    },
    "2038": {
      "apartment": 465,
      "terraced": 901,
      "semiDetached": 369,
      "detached": 119,
      "retail": 55,
      "health": 770,
      "hospitality": 376,
      "offices": 456,
      "industrial": 630,
      "warehouses": 948
    },
    "2039": {
      "apartment": 877,
      "terraced": 466,
      "semiDetached": 247,
      "detached": 734,
      "retail": 707,
      "health": 621,
      "hospitality": 847,
      "offices": 74,
      "industrial": 305,
      "warehouses": 403
    },
    "2040": {
      "apartment": 121,
      "terraced": 668,
      "semiDetached": 562,
      "detached": 810,
      "retail": 473,
      "health": 56,
      "hospitality": 946,
      "offices": 27,
      "industrial": 495,
      "warehouses": 962
    },
    "2041": {
      "apartment": 354,
      "terraced": 242,
      "semiDetached": 717,
      "detached": 279,
      "retail": 363,
      "health": 874,
      "hospitality": 502,
      "offices": 492,
      "industrial": 413,
      "warehouses": 533
    },
    "2042": {
      "apartment": 574,
      "terraced": 420,
      "semiDetached": 722,
      "detached": 129,
      "retail": 75,
      "health": 760,
      "hospitality": 568,
      "offices": 992,
      "industrial": 689,
      "warehouses": 134
    },
    "2043": {
      "apartment": 280,
      "terraced": 722,
      "semiDetached": 334,
      "detached": 523,
      "retail": 490,
      "health": 614,
      "hospitality": 986,
      "offices": 225,
      "industrial": 129,
      "warehouses": 750
    },
    "2044": {
      "apartment": 317,
      "terraced": 712,
      "semiDetached": 985,
      "detached": 256,
      "retail": 590,
      "health": 666,
      "hospitality": 782,
      "offices": 385,
      "industrial": 432,
      "warehouses": 683
    },
    "2045": {
      "apartment": 106,
      "terraced": 694,
      "semiDetached": 926,
      "detached": 819,
      "retail": 164,
      "health": 756,
      "hospitality": 532,
      "offices": 530,
      "industrial": 229,
      "warehouses": 490
    },
    "2046": {
      "apartment": 59,
      "terraced": 485,
      "semiDetached": 716,
      "detached": 171,
      "retail": 553,
      "health": 869,
      "hospitality": 239,
      "offices": 543,
      "industrial": 918,
      "warehouses": 268
    },
    "2047": {
      "apartment": 443,
      "terraced": 539,
      "semiDetached": 254,
      "detached": 413,
      "retail": 16,
      "health": 720,
      "hospitality": 322,
      "offices": 750,
      "industrial": 131,
      "warehouses": 68
    },
    "2048": {
      "apartment": 422,
      "terraced": 591,
      "semiDetached": 31,
      "detached": 484,
      "retail": 19,
      "health": 587,
      "hospitality": 729,
      "offices": 414,
      "industrial": 625,
      "warehouses": 840
    },
    "2049": {
      "apartment": 72,
      "terraced": 771,
      "semiDetached": 202,
      "detached": 996,
      "retail": 85,
      "health": 38,
      "hospitality": 475,
      "offices": 265,
      "industrial": 121,
      "warehouses": 232
    },
    "2050": {
      "apartment": 683,
      "terraced": 688,
      "semiDetached": 100,
      "detached": 785,
      "retail": 398,
      "health": 200,
      "hospitality": 510,
      "offices": 97,
      "industrial": 165,
      "warehouses": 382
    }
  }
}
```

_Note: this is just dummy data._

### POST /api/v1/calculate/buildings/policy
#### Request Body /api/v1/calculate/buildings/policy

```json
{
    "country": "Austria",
    "year": 2023,
    "population": 15000,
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

#### Response /api/v1/calculate/buildings/policy

```json
{
  "status": "success",
  "data": {
    "2025": {
      "apartment": 285,
      "terraced": 840,
      "semiDetached": 453,
      "detached": 878,
      "retail": 358,
      "health": 372,
      "hospitality": 751,
      "offices": 187,
      "industrial": 641,
      "warehouses": 95
    },
    "2026": {
      "apartment": 159,
      "terraced": 956,
      "semiDetached": 458,
      "detached": 484,
      "retail": 997,
      "health": 168,
      "hospitality": 559,
      "offices": 528,
      "industrial": 181,
      "warehouses": 559
    },
    "2027": {
      "apartment": 556,
      "terraced": 634,
      "semiDetached": 535,
      "detached": 832,
      "retail": 269,
      "health": 321,
      "hospitality": 358,
      "offices": 148,
      "industrial": 906,
      "warehouses": 393
    },
    "2028": {
      "apartment": 610,
      "terraced": 223,
      "semiDetached": 483,
      "detached": 510,
      "retail": 20,
      "health": 68,
      "hospitality": 573,
      "offices": 59,
      "industrial": 566,
      "warehouses": 656
    },
    "2029": {
      "apartment": 339,
      "terraced": 914,
      "semiDetached": 703,
      "detached": 360,
      "retail": 104,
      "health": 55,
      "hospitality": 914,
      "offices": 45,
      "industrial": 573,
      "warehouses": 495
    },
    "2030": {
      "apartment": 261,
      "terraced": 457,
      "semiDetached": 713,
      "detached": 707,
      "retail": 509,
      "health": 454,
      "hospitality": 555,
      "offices": 137,
      "industrial": 893,
      "warehouses": 131
    },
    "2031": {
      "apartment": 645,
      "terraced": 753,
      "semiDetached": 71,
      "detached": 964,
      "retail": 252,
      "health": 129,
      "hospitality": 84,
      "offices": 61,
      "industrial": 443,
      "warehouses": 217
    },
    "2032": {
      "apartment": 124,
      "terraced": 785,
      "semiDetached": 485,
      "detached": 853,
      "retail": 323,
      "health": 978,
      "hospitality": 390,
      "offices": 442,
      "industrial": 598,
      "warehouses": 581
    },
    "2033": {
      "apartment": 108,
      "terraced": 171,
      "semiDetached": 30,
      "detached": 0,
      "retail": 362,
      "health": 477,
      "hospitality": 826,
      "offices": 603,
      "industrial": 291,
      "warehouses": 562
    },
    "2034": {
      "apartment": 434,
      "terraced": 971,
      "semiDetached": 506,
      "detached": 359,
      "retail": 157,
      "health": 658,
      "hospitality": 490,
      "offices": 929,
      "industrial": 52,
      "warehouses": 614
    },
    "2035": {
      "apartment": 375,
      "terraced": 602,
      "semiDetached": 624,
      "detached": 361,
      "retail": 337,
      "health": 397,
      "hospitality": 692,
      "offices": 257,
      "industrial": 985,
      "warehouses": 758
    },
    "2036": {
      "apartment": 950,
      "terraced": 199,
      "semiDetached": 383,
      "detached": 938,
      "retail": 136,
      "health": 289,
      "hospitality": 890,
      "offices": 551,
      "industrial": 964,
      "warehouses": 890
    },
    "2037": {
      "apartment": 410,
      "terraced": 444,
      "semiDetached": 930,
      "detached": 946,
      "retail": 844,
      "health": 400,
      "hospitality": 833,
      "offices": 769,
      "industrial": 347,
      "warehouses": 897
    },
    "2038": {
      "apartment": 635,
      "terraced": 939,
      "semiDetached": 968,
      "detached": 598,
      "retail": 908,
      "health": 947,
      "hospitality": 14,
      "offices": 69,
      "industrial": 973,
      "warehouses": 839
    },
    "2039": {
      "apartment": 117,
      "terraced": 157,
      "semiDetached": 441,
      "detached": 448,
      "retail": 850,
      "health": 923,
      "hospitality": 60,
      "offices": 854,
      "industrial": 744,
      "warehouses": 276
    },
    "2040": {
      "apartment": 255,
      "terraced": 61,
      "semiDetached": 288,
      "detached": 915,
      "retail": 780,
      "health": 210,
      "hospitality": 364,
      "offices": 33,
      "industrial": 452,
      "warehouses": 311
    },
    "2041": {
      "apartment": 514,
      "terraced": 822,
      "semiDetached": 591,
      "detached": 505,
      "retail": 249,
      "health": 92,
      "hospitality": 605,
      "offices": 614,
      "industrial": 612,
      "warehouses": 999
    },
    "2042": {
      "apartment": 448,
      "terraced": 535,
      "semiDetached": 159,
      "detached": 265,
      "retail": 401,
      "health": 988,
      "hospitality": 883,
      "offices": 667,
      "industrial": 586,
      "warehouses": 999
    },
    "2043": {
      "apartment": 515,
      "terraced": 784,
      "semiDetached": 48,
      "detached": 246,
      "retail": 248,
      "health": 834,
      "hospitality": 740,
      "offices": 390,
      "industrial": 337,
      "warehouses": 456
    },
    "2044": {
      "apartment": 370,
      "terraced": 712,
      "semiDetached": 649,
      "detached": 761,
      "retail": 462,
      "health": 345,
      "hospitality": 987,
      "offices": 675,
      "industrial": 325,
      "warehouses": 840
    },
    "2045": {
      "apartment": 484,
      "terraced": 394,
      "semiDetached": 920,
      "detached": 246,
      "retail": 396,
      "health": 44,
      "hospitality": 566,
      "offices": 575,
      "industrial": 482,
      "warehouses": 458
    },
    "2046": {
      "apartment": 421,
      "terraced": 394,
      "semiDetached": 8,
      "detached": 269,
      "retail": 38,
      "health": 893,
      "hospitality": 358,
      "offices": 530,
      "industrial": 181,
      "warehouses": 152
    },
    "2047": {
      "apartment": 818,
      "terraced": 583,
      "semiDetached": 304,
      "detached": 558,
      "retail": 459,
      "health": 666,
      "hospitality": 897,
      "offices": 877,
      "industrial": 633,
      "warehouses": 771
    },
    "2048": {
      "apartment": 395,
      "terraced": 827,
      "semiDetached": 736,
      "detached": 275,
      "retail": 519,
      "health": 776,
      "hospitality": 403,
      "offices": 100,
      "industrial": 232,
      "warehouses": 94
    },
    "2049": {
      "apartment": 600,
      "terraced": 368,
      "semiDetached": 360,
      "detached": 295,
      "retail": 829,
      "health": 560,
      "hospitality": 11,
      "offices": 802,
      "industrial": 230,
      "warehouses": 256
    },
    "2050": {
      "apartment": 997,
      "terraced": 50,
      "semiDetached": 201,
      "detached": 367,
      "retail": 966,
      "health": 464,
      "hospitality": 970,
      "offices": 595,
      "industrial": 254,
      "warehouses": 937
    }
  }
}
```

_Note: this is just dummy data._
