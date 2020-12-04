
__URL:__ `/petcreation`<br>
__Method:__ `POST`<br>
__Params:__
- `id`
  - type: String
  - description: Owner id
  - example: `1f32-1ea0`
- `name`
  - type: String
  - description: Pet Name
  - example: Fluffy
- `attributes`
  - type: String
  - description: Pet Attributes in JSON form, written to a single string
  - example: "{Energetic":False, "Aggressive":True}" 
- `auth`
  - type: String
  - description: Valid authentication token
  - example: `8a4e-923b`

__Returns:__

- `id`
  - type: String
  - description: Pet id 
  - example: `1f32-1ea0`


