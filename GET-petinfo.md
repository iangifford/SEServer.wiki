__URL:__ `/petinfo`<br>
__Method:__ `GET`<br>
__Params:__
- `id`
  - type: String
  - description: Account id
- `pet_id`
  - type: String
  - description: Pet id
- `auth`
  - type: String 
  - Authorization Token

__Returns:__
- `name`
  - type: String
  - description: Pet name
- `attributes`
  - type: String
  - description: String containing attributes in JSON format. Can be JSON decoded to give another JSON object.