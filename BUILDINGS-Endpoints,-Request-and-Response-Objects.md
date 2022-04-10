# Endpoints

## GET, POST

### GET, POST /api/v1/calculate/buildings

Yearly projections for CO<sub>2</sub>e emissions from the energy use in residential and commercial buildings by country

#### Request Body

```json
{
    "baseline": {
        "country": "Poland",
        "year": 2023,
        "population": 15000,
        "residential": {
            "apartment": 1000, 
            "terraced": 1000, 
            "semidetached": 1000, 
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
    "newConstruction": {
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
            "semidetached": {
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
            "semidetached": {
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

#### Response

```json
{
    "status": "success",
    "data": {
        "baseline": {
            "2022": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2023": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2024": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2025": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2026": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2027": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2028": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2029": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2030": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2031": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2032": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2033": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2034": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2035": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2036": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2037": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2038": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2039": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2040": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2041": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2042": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2043": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2044": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2045": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2046": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2047": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2048": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2049": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2050": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            }
        },
        "newConstruction": {
            "2022": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2023": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2024": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2025": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2026": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2027": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2028": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2029": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2030": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2031": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2032": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2033": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2034": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2035": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2036": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2037": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2038": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2039": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2040": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2041": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2042": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2043": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2044": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2045": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2046": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2047": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2048": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2049": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2050": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            }
        },
        "policyQuantification": {
            "2022": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2023": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2024": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2025": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2026": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2027": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2028": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2029": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2030": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2031": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2032": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2033": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2034": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2035": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2036": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2037": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2038": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2039": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2040": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2041": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2042": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2043": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2044": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2045": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2046": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2047": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2048": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2049": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            },
            "2050": {
                "apartments": 1,
                "terraced": 1,
                "semidetached": 1,
                "detached": 1,
                "retail": 1,
                "health": 1,
                "hospitality": 1,
                "offices": 1,
                "industrial": 1,
                "warehouses": 1,
                "other": 1
            }
        }
    }
}
```

_Note: this is just dummy data._

If there are any questions about user inputs, please visit:

https://github.com/QGasSP/ggia-frontend/blob/main/buildings-inputs.md