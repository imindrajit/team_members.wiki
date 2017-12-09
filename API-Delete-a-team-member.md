Member ID is part of the URL. Also, this is soft delete. is_active column is set as False for the member id.

**URL**: /api/v1/team/member/1/ <br />
**Method**: DELETE <br />
**Description**: API end point for getting a team member details from database <br />

**SUCCESS RESPONSE HTTP STATUS CODE** - 200 <br />
**SAMPLE SUCCESS JSON RESPONSE**: <br />
{<br />
    "message": "",<br />
    "result": {}<br />
}<br />


**FAILURE RESPONSE HTTP STATUS CODE** - 400/500 <br />
**SAMPLE FAILURE JSON RESPONSE**: <br />
{<br />
"message": Error Message<br />
"result: {}<br />
}<br />



**Curl Command** - curl -X DELETE \\\
  http://localhost:8888/api/v1/team/member/1/ <br />
**Sample Response** - {"message": "", "result": {}}
