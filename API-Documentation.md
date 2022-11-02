The backend deploys a REST API, which exposes different endpoints (URLs) to the client. If the client sends a request to one of these endpoints, an actions happend on the server. 

Each endpoint has specific types of request (i.e. `GET`, `POST`, etc.). The following paragraphs give an overview of th different URLs, their different types and the parameters.

## API routes
The following table contains all API-slugs, together with the requests and a small description, that are currently supported in the Backend.

| Slug         | Requests  | Description |
|--------------|-----------|-------------|
| `api/garages` | `GET`     | Get all garages in the database. |
| `api/licence-plates` | `POST` | (Raspbery Pi) Send recognised text from licence plate. |
|`api/garage/<int:pk>`| `GET` | Get a specific garage with `id` of `pk` |

## `api/garage`