
__URL:__ `/petcreation`<br>
__Method:__ `POST`<br>
__Params:__
- `id`
  - type: String
  - description: Owner id
  - example: `1f32-1ea0`
- `auth`
  - type: String
  - description: Valid authentication token
  - example: `8a4e-923b`
- `location`
  - type: String
  - description: Address for the job
  - example: `1234 Pine Way, Baltimore, Maryland 12345`
- `lat`
  - type: Float
  - description: Float for the latitude of the job
  - example: `40.39224`
- `long`
  - type: Float
  - description: Float for the longitude of the job
  - example: `40.39224`
- `is_at_owner`
  - type: Boolean
  - description: Whether the job is at the owner's location or not
  - example: `True`
- `start_datetime`
  - type: String
  - description: Start date + time of the job in the format of your choosing (However is easiest for you to parse in the app)
  - example: `12/04/2020 21:30`
- `end_datetime`
  - type: String
  - description: End date + time in the format of your choosing (However is easiest for you to parse in the app)
  - example: `12/04/2020 23:30`
- `pet_id`
  - type: String
  - description: Valid ID of the pet which the job is for
  - example: `8a4e-923b`
- `details`
  - type: String
  - description: String with any additional information about the job that the user wants to supply.
  - example: `Key is under the mat. Feed twice a day and refill water bowl.`

__Returns:__
- `job_id`
  - type: String
  - description: ID of the created job 
  - example: `1f32-1ea0`
- `success`
  - type: Boolean
  - description: Represents if the request was successful
  - example: `True`

