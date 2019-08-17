[Design](https://restfulapi.net/)
[AWS](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-using-start-api.html)
- documentation: manage in separate .md's, merge into endpoint.md
```
Signin Endpoint
URL: /v1/signin
Method: POST
Data Params:
{
  "email": "nickhsine@twreporter.org",
  "destination": "https://www.twreporter.org"
}
- Required: `email` 
- Optional:`destination`
- Explain: 

`email` is the user email, the activation email will be sent to.

`destionation` is the redirect URL after user signed in.
Response:
Code: 200 
Content:
{
  "data": {
  	"email": "nickhsine@twreporter.org",
"destination": "https://www.twreporter.org"
  },
    "status": "success"
}
Code: 400 
Content: {"status": "fail", "data": "{"email":"email is required", "destination":"destination is optional"}"}
Code: 500 
Content: {"status": "error", "message": "Internal server error: Sending activation email occurs error"}
```