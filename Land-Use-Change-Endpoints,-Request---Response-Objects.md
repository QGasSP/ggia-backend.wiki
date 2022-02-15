# Endpoints

## GET, POST

### GET, POST /api/v1/calculate/land-use-change

yearly projections for ????

#### Request Body

```json
{
}
```

_Note: this is just example data._

|          Name                | Required   |  Type   | Description              |
| ----------------------------:|:----------:|:-------:|:------------------------ |
|     `country`                | required   | string  | Name of the country      |
|     `year`                   | optional   | integer | Year                     |
|     `population`             | required   | integer | The number of population |
|     `settlement_distribution`| required   | object  | Division of settlements  |

#### Response

```json
{

}
```

_Note: this is just example data._

If there are any questions about user inputs, please visit:

https://github.com/QGasSP/ggia-frontend/blob/main/land-use-change-inputs.md