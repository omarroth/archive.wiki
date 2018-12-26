When sending an invalid request, the server will a 403 and one of the following errors in this format:

```javascript
{
  "error": ERROR
  "error_code": ERROR_CODE,
  // Any extra data...
}
```

```
ERROR_CODE : ERROR
         1 : Too many workers for IP
         2 : Worker does not exist
         3 : Worker is disabled
         4 : Worker must commit #{batch_id}
         5 : Worker isn't allowed access to #{batch_id}
         6 : Cannot commit with empty batch_id
         7 : Batch #{batch_id} does not exist
         8 : Invalid size for #{batch_id}
```

When sending an error containing `batch_id` the server will include the `batch_id` as an extra param, example:

```javascript
{
  "error": "Worker must commit aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa",
  "error_code": 4,
  "batch_id": "aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa"
}
```
