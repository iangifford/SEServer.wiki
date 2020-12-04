__URL:__ `/petdelete`<br>
__Method:__ `DELETE`<br>

__Params:__
- `id`
    - type: String
    - description: Valid ID of the pet you're trying to delete
- `name`
    - type: String
- `attributes`
    - type: String
- `auth`
    - type: String
    - description: Valid authentication token for the account's pet you're trying to delete

__Returns:__
- `msg`
    - type: String
    - description: Success or Failure message along with corresponding HTTP status code
    - Example: `Pet Deleted` 200 