##Get All Team Members

**URL**: /api/v1/team/members <br />
**Method**: GET <br />
**Description**: API end point for getting all team member details from database <br />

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
        },<br />
        {<br />
            "phone_number": "8876543210",<br />
            "first_name": "Bill",<br />
            "last_name": "Gates",<br />
            "role": "admin",<br />
            "email": "bill.gates@gmail.com",<br />
            "unique_id": 2<br />
        }<br />
    ]<br />
}<br />


**FAILURE RESPONSE HTTP STATUS CODE** - 400/500 <br />
**SAMPLE FAILURE JSON RESPONSE**: <br />
{<br />
"message": Error Message<br />
"result: {}<br />
}<br />



**Curl Command** - curl -X GET \\\
  http://localhost:8888/api/v1/team/members <br />
**Sample Response** - {"message": "", "result": [{"phone_number": "9867554310", "first_name": "Stephen", "last_name": "Curry", "role": "admin", "email": "steph_curry@gmail.com", "unique_id": 1}]}
