# RPC API Contract
This contract should respect the [json-rpc 2.0 Specifications](http://www.jsonrpc.org/specification). HTTP POST is the preferred method for sending JSON-RPC.

Thus, all requests should respect the next form:
* **_URL:_** `http://{{CABINET_SERVER}}/api/`
* **_HTTP Method:_** `post`
* **_Headers:_** `content-type: application/json`

Below, is the list of RPC services and the payload format that should be respected:

### Auth
This section will be defined in the future.

### List user item names

```
Payload =  {
  'jsonrpc': '2.0',
  'id'     : <request-number>,
  'method' : 'get_all',
  'params' : Null
}
```

### Get item by name

```
Payload =  {
  'jsonrpc': '2.0',
  'id'     : <request-number>,
  'method' : 'get_item_by_name',
  'params' : {
    'name' : '<item_name>'
  }
}
```

### Add item

```
Payload =  {
  'jsonrpc': '2.0',
  'id'     : <request-number>,
  'method' : 'add_item',
  'params' : {
    'item' : {
      'name'    : '<item_name>',
      'tags'    : [<list_of_tags>],
      'content' : {
        // WHATEVER YOU WANT TO SAVE!!! =)
      }
    }
  }
}
```

***

## Notes:

* The id in the payload is used in RPC requests, the server then responds with the same id (Or null if it couldn't be parsed from the request). The idea behind this is because you're not guaranteed to get your answers back in the order you asked for them; the id is to help you sort that out. Of course RPC over HTTP solve several issues, but for now, let's keep with what the standard specifies.