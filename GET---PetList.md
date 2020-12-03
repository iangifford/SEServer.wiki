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
- `JSON array of all pets, with the ids being the keys and the names being the values.`
- `example`: <br>
```
{
    "287a-28be":"Fluffy",
    "8ae5-b36f":"Spot"
}
```