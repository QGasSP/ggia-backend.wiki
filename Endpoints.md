# Endpoints

## GET

```[/calc/emission](#get-calc-emission)```

### GET /calc/emission

Get information about CO2 emission for given values

#### Request Body
```json
{
  "country": "CountryName"
  "year": 0000
  "population": 0000
}
```

|          Name   | Required   |  Type   | Description              |
| ---------------:|:----------:|:-------:|:------------------------ |
|     `country`   | required   | string  | Name of the country      |
|     `year`      | optional   | integer | Year                     |
|     `population`| optional   | integer | The number of population |

#### Response
```json
// For any request
{
    "Inland waterways freight": 0.0,
    "Metro": 0.0,
    "Motor coaches, buses and trolley buses": 0.0,
    "Passenger cars": 0.0,
    "Passenger trains": 0.0,
    "Rail freight": 0.0,
    "Road freight": 0.0,
    "Tram, light train": 0.0,
    "total": 0.0
}
```
