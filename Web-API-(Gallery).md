**All API methods expect to receive the parameters as content type `application/x-www-form-urlencoded`.**

### /echo/{{param}}

  * **Method**: POST
  * **Parameters**:
    * `param`: The name of the parameter in this request that you want to have echoed
  * **Response Type**: `text/plain`
  * **Description**: Responds with the value of the parameter in the request whose name matches the value of `param`
  * **Error Conditions**:
    * There is no parameter whose name matches the value of `param` (HTTP 422)

### /new-session

  * **Method**: POST
  * **Parameters**: None
  * **Response Type**: `text/plain`
  * **Description**: Automatically generates a semi-random name (of form `{{adjective}} {{animal}}`) for a session.  Starts a session with the generated name and responds with that name.
  * **Error Conditions**: None

### /file-uploads

  * **Method**: POST
  * **Parameters**:
    * `session-id` (*required*): The name of the session that the item should be uploaded into (as received after POSTing to `/new-session`)
    * `image` (*required*): A base64-encoded image for the item **as a file, optionally GZipped**
    * `metadata`: Lightweight data
    * `data` (*required*): Heavyweight data **as a file, optionally GZipped**
  * **Response Type**: `text/plain`
  * **Description**: Stores the supplied information in the database for retrieval later (see `/uploads/{{session-id}}/{{item-id}}`).  Responds with the name that is automatically generated for the uploaded item.  Differs from `/uploads` only in that the `data` and `image` are files
  * **Error Conditions**:
    * A required parameter is missing (HTTP 422)

### /uploads

  * **Method**: POST
  * **Parameters**:
    * `session-id` (*required*): The name of the session that the item should be uploaded into (as received after POSTing to `/new-session`)
    * `image` (*required*): A base64-encoded image for the item
    * `metadata`: Lightweight data
    * `data` (*required*): Heavyweight data
  * **Response Type**: `text/plain`
  * **Description**: Stores the supplied information in the database for retrieval later (see `/uploads/{{session-id}}/{{item-id}}`).  Responds with the name that is automatically generated for the uploaded item.
  * **Error Conditions**:
    * A required parameter is missing (HTTP 422)

### /uploads/{{session-id}}/{{item-id}}

  * **Method**: GET
  * **Parameters**:
    * `session-id`: The name of the session that contains the item of interest (as received after POSTing to `/new-session`)
    * `item-id`: The name of the item to be retrieved (as received after POSTing to `/uploads`)
  * **Response Type**: `text/plain`
  * **Description**: Returns the value that was supplied for `data` when `/uploads` was POSTed to.
  * **Error Conditions**:
    * No item with name `{{item-id}}` is stored in the session `{{session-id}}` (HTTP 404)

### /comments

  * **Method**: POST
  * **Parameters**:
    * `session-id` (*required*): The name of the session that contains the item of interest (as received after POSTing to `/new-session`)
    * `item-id` (*required*): The name of the item for which to upload a comment (as received after POSTing to `/uploads`)
    * `comment` (*required*): The comment to be posted
    * `author` (*required*): The name of the author of the comment
    * `parent`: The UUID of the parent comment (if any) (as found in after GETting from `/comments/{{session-id}}/{{item-id}}`)
  * **Response Type**: `text/plain`
  * **Description**: Stores the supplied information in the database for retrieval later (see `/comments/{{session-id}}/{{item-id}}`).  Responds with empty text.
  * **Error Conditions**:
    * A required parameter is missing (HTTP 422)

### /comments/{{session-id}}/{{item-id}}

  * **Method**: GET
  * **Parameters**:
    * `session-id`: The name of the session that contains the item of interest (as received after POSTing to `/new-session`)
    * `item-id`: The name of the item for which comments should be retrieved (as received after POSTing to `/uploads`)
  * **Response Type**: `application/json`
  * **Description**: Returns a JSON array of the comments, where each comment has the form: `{ uuid: <string of a UUID>, comment: <string>, author: <string>, parent: <string|undefined>, time: <number of POSIX time milliseconds> }`.
  * **Error Conditions**: None

### /names/{{session-id}}

  * **Method**: GET
  * **Parameters**:
    * `session-id`: The name of the session of interest (as received after POSTing to `/new-session`)
  * **Response Type**: `application/json`
  * **Description**: Returns a JSON array of the names of the items in the session (as would be received after uploading the items with POSTs to `/uploads`)
  * **Error Conditions**: None

### /data-lite

  * **Method**: POST
  * **Parameters**:
    * `session-id` (*required*): The name of the session containing the items of interest (as received after POSTing to `/new-session`)
    * `names` (*required*): A JSON array of the names of the items for which the lite data should be retrieved (as received after each was POSTed to `/uploads`)
  * **Response Type**: `application/json`
  * **Description**: Returns a JSON array of the items, where each item has the form: `{ uploadName: <string of 'item-id'>, base64Image: <string of uploaded 'image'>, metadata: <string of uploaded 'metadata'> }`
  * **Error Conditions**:
    * A required parameter is missing (HTTP 422)
    * `names` is not a valid JSON array (HTTP 422)

