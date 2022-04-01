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
            "warehouses": 1000,
            "other": 1000
        }
    },
    "newSettlement": {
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
            },
            "other": {
                "floorArea": 1000,
                "startYear": 2025,
                "endYear": 2030,
                "renewableEnergyPercent": 0.1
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
                "renewableEnergyPercent": 0.1
            },
            "retrofit2": {
                "unitType": "apartment",
                "numberOfUnits": 13,
                "energyUseBefore": "D",
                "energyUseAfter": "A",
                "renewableEnergyPercent": 0.1
            },
            "retrofit3": {
                "unitType": "apartment",
                "numberOfUnits": 13,
                "energyUseBefore": "D",
                "energyUseAfter": "A",
                "renewableEnergyPercent": 0.1
            },
            "retrofit4": {
                "unitType": "apartment",
                "numberOfUnits": 13,
                "energyUseBefore": "D",
                "energyUseAfter": "A",
                "renewableEnergyPercent": 0.1
            },
            "retrofit5": {
                "unitType": "apartment",
                "numberOfUnits": 13,
                "energyUseBefore": "D",
                "energyUseAfter": "A",
                "renewableEnergyPercent": 0.1
            },
            "retrofit6": {
                "unitType": "apartment",
                "numberOfUnits": 13,
                "energyUseBefore": "D",
                "energyUseAfter": "A",
                "renewableEnergyPercent": 0.1
            }
        },
        "commercialRetrofit": {
            "retrofit1": {
                "buildingType": "retail",
                "energyDemandReductionPercent": 13,
                "renewableEnergyPercent": 0.1
            },
            "retrofit2": {
                "buildingType": "retail",
                "energyDemandReductionPercent": 13,
                "renewableEnergyPercent": 0.1
            },
            "retrofit3": {
                "buildingType": "retail",
                "energyDemandReductionPercent": 13,
                "renewableEnergyPercent": 0.1
            },
            "retrofit4": {
                "buildingType": "retail",
                "energyDemandReductionPercent": 13,
                "renewableEnergyPercent": 0.1
            },
            "retrofit5": {
                "buildingType": "retail",
                "energyDemandReductionPercent": 13,
                "renewableEnergyPercent": 0.1
            },
            "retrofit6": {
                "buildingType": "retail",
                "energyDemandReductionPercent": 13,
                "renewableEnergyPercent": 0.1
            }
        }
    }
}
```

_Note: this is just dummy data._

#### Response

```json
{
}
```

_Note: this is just dummy data._

If there are any questions about user inputs, please visit:

https://github.com/QGasSP/ggia-frontend/blob/main/buildings-inputs.md