__URL:__ `/petinfo`<br>
__Method:__ `GET`<br>
__Params:__
- `id`
  - type: String
  - description: Account id
  - example: `1f32-1ea0`
- `pet_id`
  - type: String
  - description: Pet id
  - example: `8ac3-d3ea`
- `auth`
  - type: String 
  - Authorization Token
  - example: `8ac3-d3ea`

__Returns:__
- `name`
  - type: String
  - description: Pet name
  - example: `Fluffy`
- `attributes`
  - type: String
  - description: String containing attributes in JSON format. Can be JSON decoded to give another JSON object.
  - example: `{"Aggressive":false,"Eats":"Kibble"}`