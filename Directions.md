## GET /api/v1/users/:user_id/directions
Return list of user's directions

### Request parameters
* `user_id` - type: `integer` - id or nickname of user

### Response example
```json
"directions": [
    {
      "id": 1600,
      "title": "Another direction",
      "description": "Description for this direction",
      "percents_result": null
    },
    {
      "id": 329,
      "title": "Rails 41",
      "description": "Rails 4 description",
      "percents_result": 0
    },
    {
      "id": 325,
      "title": "adaw",
      "description": "awdawd",
      "percents_result": 0
    },
    ...
]
```