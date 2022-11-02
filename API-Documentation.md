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

| Model Name | Writables | Read-only properties |
|------------|-----------|----------------------|
| User       |* `first_name` | |
