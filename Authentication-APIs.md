## This Page documents the Authentication APIs provided by release.io

### 1. `/api/createAccount`

Used to create a new account.

**TYPE:** GET

**Parameters:**

`username: string`

`password: string`

**Response:**

- BadRequest (400): _Empty parameters in Request Body_

- BadRequest (400): _Illegal username or password!_

- Conflict (409): _Username Already Exists_

- OK (200): _`{username: "<username>", authToken: "<authToken>"}`_