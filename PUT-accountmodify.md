__URL:__ `/accountmodify`<br>
__Method:__ `PUT`<br>

__Params:__
- `is_owner`
  - type: Boolean
- `is_sitter`
  - type: Boolean
- `is_shelter`
  - type: Boolean
- `is_admin`
  - type: Boolean
- `first_name`
  - type: String
- `last_name`
  - type: String
- `email`
  - type: String
- `password`
  - type: String
- `phone_number`
  - type: String
- `address`
  - type: String
- `auth`
  - type: String
  - description: Valid authentication token for the account you're trying to change
- `id`
  - type: String
  - description: Valid ID of the account you're trying to update the info for

__Returns:__
- `success`
  - type: Boolean
  - description: True if the account was successfully created, false otherwise
  - example: `True`
