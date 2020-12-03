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
- `pet_id`
  - type: String
  - description: Pet Id
  - example: `2876-23a2`

__Returns:__
- `list of all pets in form of dictionary`
- `example`: {"name":Fluffy,"Aggressive":False}