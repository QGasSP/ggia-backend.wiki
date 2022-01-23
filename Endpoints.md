# Endpoints

## GET POST

[/calc/emission](#get-post-calcemission)
[/api/v1/calculate/transport](#get-post-apiv1calculatetransport)

### GET POST /calc/emission
> **Note: This endpoint is deprecated**

Get information about CO2 emission for given values

#### Request Body
```json
{
  "country": "CountryName"
  "year": 0
  "population": 0
}
```

|          Name   | Required   |  Type   | Description              |
| ---------------:|:----------:|:-------:|:------------------------ |
|     `country`   | required   | string  | Name of the country      |
|     `year`      | optional   | integer | Year                     |
|     `population`| optional   | integer | The number of population |

#### Response
```json
{
    "bus": 0.0,
    "car": 0.0,
    "metro": 0.0,
    "rail_transport": 0.0,
    "road_transport": 0.0,
    "total": 0.0,
    "train": 0.0,
    "tram": 0.0,
    "waterways_transport": 0.0
}
```

### GET POST /api/v1/calculate/transport

Get information about CO2 emissions and yearly projections for given values

#### Request Body
```json
{
    "country": "Finland",
    "year": 2022,
    "population": 21000,
    "settlement_distribution": {
        "metropolitan_center": 0.0, 
        "urban": 0.0, 
        "suburban": 0.0, 
        "town": 0.0, 
        "rural": 0.0
    }
}
```

|          Name                | Required   |  Type   | Description              |
| ----------------------------:|:----------:|:-------:|:------------------------ |
|     `country`                | required   | string  | Name of the country      |
|     `year`                   | optional   | integer | Year                     |
|     `population`             | required   | integer | The number of population |
|     `settlement_distribution`| required   | object  | Division of settlements  |

#### Response
```json
{
    "status": "success",
    "data": {
        "emissions": {
            "bus": 0.05611070833333333,
            "car": 1.3593617857142857,
            "metro": 0.0,
            "tram": 0.0027191999999999997,
            "train": 0.006757228460255699,
            "rail_transport": 0.25755,
            "road_transport": 0.1345,
            "waterways_transport": 0.0005002499999999999,
            "total": 1.8174991725078748
        },
        "projections": {
            "bus": {
                "2022": 0.05599904523217246,
                "2023": 0.055887604346138285,
                "2024": 0.055776385233011636,
                "2025": 0.055665387451453406,
                "2026": 0.055554610561002755,
                "2027": 0.05544405412207538,
                "2028": 0.05533371769596179,
                "2029": 0.05522360084482555,
                "2030": 0.05527871421892218,
                "2031": 0.05533388259638617,
                "2032": 0.0553891060321111,
                "2033": 0.055444384581045336,
                "2034": 0.05549971829819209,
                "2035": 0.05555510723860946,
                "2036": 0.05561055145741046,
                "2037": 0.05566605100976315,
                "2038": 0.05572160595089065,
                "2039": 0.05577721633607118,
                "2040": 0.05583288222063812,
                "2041": 0.05588860365998008,
                "2042": 0.055944380709540935,
                "2043": 0.05600021342481991,
                "2044": 0.05605610186137162,
                "2045": 0.056112046074806125,
                "2046": 0.056168046120788954,
                "2047": 0.05622410205504124,
                "2048": 0.05628021393333969,
                "2049": 0.05633638181151667,
                "2050": 0.0563926057454603
            },
            "car": {
                "2022": 0.0
            },
            "metro": {
                "2022": 0.0,
            },
            "tram": {
                "2022": 0.0
            },
            "train": {
                "2022": 0.0
            },
            "rail_transport": {
                "2022": 0.0
            },
            "road_transport": {
                "2022": 0.0
            },
            "waterways_transport": {
                "2022": 0.0,
            },
            "population": {
                "2022": 0.0,
            }
        }
    }
}
```
