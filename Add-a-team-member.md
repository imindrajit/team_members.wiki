# Add team Member <br />

**URL**: /api/v1/team/member <br />
**Method**: POST <br />
**Description**: API end point for adding a team member <br />

SAMPLE REQUEST BODY:
{
	"first_name": "Stephen",
	"last_name": "Curry",
	"email": "steph.curry@gmail.com",
	"phone_number": "9876543210",
	"role": "admin"
}

RESPONSE HTTP STATUS CODE - 200
SAMPLE SUCCESS JSON RESPONSE:
{
    "message": "",
    "result": [
        {
            "phone_number": "9876543210",
            "first_name": "Stephen2",
            "last_name": "Curry2",
            "role": "admin",
            "email": "steph.curry2@gmail.com",
            "unique_id": 17
        }
    ]
}



Curl Command - curl -X POST \
  http://localhost:8888/api/v1/team/member \
  -H 'content-type: application/json' \
  -d '{
        "first_name": "Stephen",
        "last_name": "Curry",
        "email": "steph.curry@gmail.com",
        "phone_number": "9876543210",
        "role": "admin"
}'

Sample Response - {"message": "", "result": [{"phone_number": "9876543210", "first_name": "Stephen", "last_name": "Curry", "role": "admin", "email": "steph.curry@gmail.com", "unique_id": 1}]}
