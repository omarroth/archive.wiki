At a high-level, the flow looks like this:

```crystal
create worker

loop
   get objects from /api/batches

   annotations = download from youtube given `objects`
   gzipped_annotations = gzip annotations

   commit batch_id with gzipped_annotations.size

   if upload_url == ""
       # No need to upload to S3, we can request a new batch
   else
       puts gzipped_annotations to upload_url
       finalize batch_id
   end
end
```

The reference implementation [here](https://github.com/omarroth/archive/blob/master/src/worker.cr) provides more details on how the worker should function.

Also see [List of API endpoints](https://github.com/omarroth/archive/wiki/List-of-API-endpoints) and [List of error codes](https://github.com/omarroth/archive/wiki/List-of-error-codes) for information on the expected format of each request.

Of note:

- For requests to `/api/...`, the worker SHOULD include `Content-Type: application/json` in it's headers. Otherwise, the request will not be properly parsed.
- A worker can request `/api/batches` after being interrupted to get the currently assigned batch. The server will return a 403 and the current `batch_id` in the error response, which the worker can then request from `/api/batches/{batch_id}`
- When downloading annotations, the worker SHOULD include empty strings when receiving a non-200 response from YouTube, like this:

```json
{ "AAAAAAAAAAA": "" }
```

- The worker SHOULD NOT format the JSON content in any way to ensure the gzipped size is consistent. The expected format looks like this:

```javascript
{"AAAAAAAAAAA":"<xml>...</xml>","BBBBBBBBBBB":"<xml>...</xml>", ...}
```

- The JSON content is compressed using standard settings, the same as if you had run `gzip content.json` from the command line
- The `content_size` sent to the server refers to the GZIP'd size, NOT the uncompressed size
- There are no requirements for headers sent to the `upload_url`, in Crystal the code is:

```crystal
s3_client.put(upload_url, body: content)
```
