Member ID is part of the URL

**URL**: /api/v1/team/member/1/ <br />
**Method**: PUT <br />
**Description**: API end point for updating a team member <br />

**SAMPLE REQUEST BODY**: <br />
{<br />
	"email": "steph_curry@gmail.com",<br />
	"phone_number": "9867554310",<br />
}<br />

**SUCCESS RESPONSE HTTP STATUS CODE** - 200 <br />
**SAMPLE SUCCESS JSON RESPONSE**: <br />
{<br />
    "message": "",<br />
    "result": [<br />
        {<br />
            "phone_number": "9867554310",<br />
            "first_name": "Stephen",<br />
            "last_name": "Curry",<br />
            "role": "admin",<br />
            "email": "steph_curry@gmail.com",<br />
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



**Curl Command** - curl -X PUT \<br />
  http://localhost:8888/api/v1/team/member/1/ \<br />
  -H 'content-type: application/json' \<br />
  -d '{<br />
        "email": "steph_curry@gmail.com",<br />
        "phone_number": "9867554310"<br />
}'<br />

**Sample Response** - {"message": "", "result": [{"phone_number": "9867554310", "first_name": "Stephen", "last_name": "Curry", "role": "admin", "email": "steph_curry@gmail.com", "unique_id": 1}]}
