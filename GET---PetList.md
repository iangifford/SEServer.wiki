__URL:__ `/petlist`<br>
__Method:__ `get`<br>
__Params:__
- `id`
  - type: String
  - description: Account id
  - example: `24f2-87ac`
- `auth`
  - type: String
  - description: Authorization token
  - example: `2876-23a2`


__Returns:__
- `list of all pets in form of dictionary`
- `example`: <br>
```
{"287a-28be":
    {"name":Fluffy,"attributes":"{"aggressive":False}"},
"8ae5-b36f":
    {"name":"Spot","attributes":"{"aggressive":True}"}
}
```