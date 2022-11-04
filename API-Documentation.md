The backend deploys a REST API, which exposes different endpoints (URLs) to the client. If the client sends a request to one of these endpoints, an actions happend on the server. 

Each endpoint has specific types of request (i.e. `GET`, `POST`, etc.). The following paragraphs give an overview of th different URLs, their different types and the parameters.

## API routes
The following table contains all API-slugs, together with the requests and a small description, that are currently supported in the Backend.

| Slug         | Requests  | Description |
|--------------|-----------|-------------|
| `api/garages` | `GET`     | Get all garages in the database. |
| `api/licence-plates` | `POST` | (Raspbery Pi) Send recognised text from licence plate. |
|`api/garage/<int:pk>`| `GET` | Get a specific garage with `id` of `pk` |

## Backend models
This sections contains all the API models and their properties. Note that there is a difference between read-only properties, which are sent in a `GET`-request, but cannot be set in a `POST`-request (mostly because they are calculated from data in the database, but aren't contained _in_ the database) and writable attributes, which can be queried with a `GET`-request, and be set with a `POST`/`PUT`-request. A second note is that the API uses lowerCamelCase, but the database itself uses snake_case. If a model contains the field `first_name`, the corresponding attribute in the API is `firstName`.

### User
The user model contains all necessary information about the user. Note the information about a licence plate is stored in the `LicencePlate`-model.

```python
User(
  id: int,
  email: str,
  first_name: str | None,
  last_name: str | None,
  role: int[0, 1, 2, 3]
)
```
The `role`-field indicates which type the user is. There are four different roles: `GENERATED_USER`, `NORMAL_USER`, `GARAGE_OWNER` and `ADMIN`, which are assigned 0, 1, 2, 3 respectively.

### Garage
The garage model contains all necessary information about a single garage. The parking lots which are attributed to a `Garage` are stored in a separate table and model. Each garage can have many parking lots.

```python
Garage(
  id: int,
  name: str,
  owner: User
)
```
### Parking lot
The `ParkingLot`-model contains the neccessary information per parking lot. Each parking lot is assigned to _one_ garage:
```python
ParkingLot(
  id: int,
  garage: Garage,
  floor_number: int,
  occupied: bool
)
```

### Licence plates
The `LicencePlate`-model contains all neccessary information about a given licence plate, which is an abstraction for a vehicle. Note that a user can have many licence plates, but a licence plate can only have one user. The `garage`-field is used to check if the licence plate is inside a garage.
```python
LicencePlate(
  id: int,
  user: User
  licence_plate: str
  garage: Garage
)
```
## Queries
This sections contains the different queries of the API. A `GET`-request doesn't need any parameters to be sent (this will change in the near future) a `POST`- or `PUT`-request needs query parameters which represent the values which are posted or updated in the database.

Every response will contain either a `data`-field which contains an array of the requested data (or returns the posted data in case of `POST`-request) or an `errors`-field, which contains an array of the server side errors.
### Garage

* API route: `GET api/garages/`
```JavaScript
{
    "data": [
        {
            "id": number,
            "owner": number,
            "name": String,
            "isFull": boolean,
            "unoccupiedLots": number,
            "parkingLots": number
        },
  ]
}
```

### Parking lots
* API route:  `GET api/parking-lots/`
```JavaScript
{
    "data": [
        {
            "id": number,
            "garageId": number,
            "name": String,
            "floorNumber": boolean,
            "occupied": number,
        },
  ]
}
```

### Licence Plates
* API route: `POST api/licence-plates/`
* Query params:
```JavaScript
{
  "garageId": number,
  "licencePlate": String,
}
```
* Response:
```JavaScript
{
  "garageId": number,
  "licencePlate": String,
}
```