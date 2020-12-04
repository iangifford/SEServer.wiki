__URL:__ `/petmodify`<br>
__Method:__ `PUT`<br>

__Params:__
- `id`
  - type: String
  - description: Valid ID of the user that owns the pet
- `pet_id`
    - type: String
    - description: Valid ID of the pet you're trying to update the info for
- `name`
    - type: String
- `attributes`
    - type: String
- `auth`
    - type: String
    - description: Valid authentication token for the account's pet you're trying to change

__Returns:__
- `msg`
    - type: String
    - description: Success or Failure message along with corresponding HTTP status code
    - Example: `{"msg":"Pet Information Modified"}` - 200