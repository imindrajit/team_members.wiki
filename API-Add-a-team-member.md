**URL**: /api/v1/team/member <br />
**Method**: POST <br />
**Description**: API end point for adding a team member <br />

**SAMPLE REQUEST BODY**: <br />
{<br />
	"first_name": "Stephen",<br />
	"last_name": "Curry",<br />
	"email": "steph.curry@gmail.com",<br />
	"phone_number": "9876543210",<br />
	"role": "admin"<br />
}<br />

**SUCCESS RESPONSE HTTP STATUS CODE** - 200 <br />
**SAMPLE SUCCESS JSON RESPONSE**: <br />
{<br />
    "message": "",<br />
    "result": [<br />
        {<br />
            "phone_number": "9876543210",<br />
            "first_name": "Stephen",<br />
            "last_name": "Curry",<br />
            "role": "admin",<br />
            "email": "steph.curry@gmail.com",<br />
            "unique_id": 1<br />
        }<br />
    ]<br />
}<br />


**FAILURE RESPONSE HTTP STATUS CODE** - 400/500 <br />
**SAMPLE FAILURE JSON RESPONSE**: <br />
{<br />
"message": Error Message<br />
"result: {}<br />
}<br />



**Curl Command** - curl -X POST \ <br />
  http://localhost:8888/api/v1/team/member \ <br />
  -H 'content-type: application/json' \ <br />
  -d '{ <br />
        "first_name": "Stephen", <br />
        "last_name": "Curry", <br />
        "email": "steph.curry@gmail.com", <br />
        "phone_number": "9876543210", <br />
        "role": "admin" <br />
}' <br />

**Sample Response** - {"message": "", "result": [{"phone_number": "9876543210", "first_name": "Stephen", "last_name": "Curry", "role": "admin", "email": "steph.curry@gmail.com", "unique_id": 1}]}
