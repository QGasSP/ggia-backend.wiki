# Endpoints

## GET

[/calc/emission](#get-calcemission)

### GET /calc/emission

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
