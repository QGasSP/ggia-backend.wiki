# Migration

For migration and, most importantly, DB operations, we use `flask_sqlalchemy` and `flask_migrate.` Since we are working with the PostgreSQL database, we need the `psycopg2` package. You can find them in the `requirements.txt` file. 

## Configurations
You might need to install all the required packages. 
```bash
$ pip install psycopg2
$ pip install SQLAlchemy
$ pip install Flask-SQLAlchemy
$ pip install Flask-Migrate
```
You also need to add the configuration for your database. 
```python
SQLALCHEMY_DATABASE_URI = "postgresql://<username>:<password>@<host>:<port>/<db-name>"
```

## Creating models
Before migration, we need to define the models we are using in our project. That's why we need to create a `models.py` file with the required models. 

Below there is an example of the `models.py` file:

```python
from flask_sqlalchemy import SQLAlchemy

db = SQLAlchemy()


class Country(db.Model):
    __tablename__ = 'countries'

    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String)

    transport_modes = db.relationship("TransportMode")

    def __init__(self, name):
        self.name = name

    def __repr__(self):
        return f"{self.name}"
```

## Migration

After defining the models, we need to migrate. 

* First, we initialize the new migration repository:
  ```bash
  flask db init
  ```
  > You don't need to reinitialize for the successive migrations. 

* Second, we autogenerate a new revision file:
  ```bash
  flask migrate -m "migration message."
  ```
  > It creates a revision file that has upgrade and downgrade functions.

* Lastly, we upgrade the migration to the latest version:
  ```bash
  flask upgrade
  ```
