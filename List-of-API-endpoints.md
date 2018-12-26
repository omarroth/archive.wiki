### Formatting

Copied from https://cadence.gq/about/api

```
- POST /api/fake/{fakeID}
    ^ This is the method and endpoint. Anything in curly braces { } should be substituted for a value.
      Values should not include the curly braces.
      Example: /api/fake/ab472c/info

    B something : JSON
        B content : string
    ^ This is the POST body, indicated by a B character.
      Often the body will be a JSON object. This object should be converted to a string for sending.
      The second line shows the contents of the JSON object.

    R Array/JSON
        R fakeID : integer
    ^ This is the return value, indicated by a R character.
      The notation "Array/JSON" indicates an array containing JSON objects.
      Similarly, "Array/integer" would indicate an array of integers.
      "204" indicates HTTP 204 No Response, and a successful operation.
```

For all requests have a JSON body, `Content-Type: application/json` MUST be set.

### Supplementary

```
- GET /api/stats
    R JSON
        R batch_count : integer
        R batch_finished : integer
        R batch_remaining : integer
        R estimated_video_count : integer
        R estimated_video_finished : integer
        R estimated_video_remaining : integer
        R channel_count : integer
        R worker_count : integer

    Get info about remaining work.

- GET /api/workers
    R JSON
        R workers : Array/string

    Get list of worker IDs created by the requester's IP.
```

### Main flow

See [Main flow](https://github.com/omarroth/archive/wiki/Main-flow) for more information.

```
- POST /api/workers/create
    R JSON
        R worker_id : string
        R s3_url : String

    Creates a new worker.
    The client SHOULD remember the worker_id, as the number of workers
    that can be created from a given IP is limited.

- POST /api/batches
    B JSON
        B worker_id : string

    R JSON
        R batch_id : string
        R objects : Array/string

    Assign batch to a given worker.
    `batch_id` is a string identifying the batch assigned.
    `objects` is a list of video IDs that the worker should process.

- POST /api/batches/{batch_id}
    B JSON
        B worker_id : string

    R JSON
        R batch_id : string
        R objects: Array/string

    Get objects from a specific batch.
    A worker can only request the batch it has currently been assigned.

- POST /api/commit
    B JSON
        B worker_id : string
        B batch_id : string
        B content_size : integer

    R JSON
        R upload_url : string

    Requests an upload_url to upload the current batch.
    `content_size` refers to the size of the gzipped data.
    If the batch needs to be pushed, the server will return an absolute
    URL (http://example.com/batch.json.gz) to where the worker can PUT the current batch.

    If the server returns an empty string, then the worker can immediately request
    new work, and should NOT request /api/finalize.

- POST /api/finalize
    B JSON
        B worker_id : string
        B batch_id : string

    R 204

    Indicate that a worker has finished uploading to S3.
    After a worker has PUT to S3, the server will return a 204 indicating the batch has been
    acknowledged, and the worker can request a new batch.
```

See [List of error codes](https://github.com/omarroth/archive/wiki/List-of-error-codes) for information about handling errors returned by the server.
