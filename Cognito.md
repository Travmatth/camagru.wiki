- Cognito Javascript Docs [[0]](https://docs.aws.amazon.com/cognito/latest/developerguide/setting-up-the-javascript-sdk.html)
# Testing
- mock user within tests:
https://lumigo.io/blog/sftt-2-using-cognito-in-serverless-integration-testing/
https://stackoverflow.com/questions/41404878/aws-cognito-test-environment
https://www.mtmckenna.com/posts/2019/01/05/working-locally-with-cognito
- e2e testing [[0]](https://blog.logrocket.com/end-to-end-testing-react-apps-with-puppeteer-and-jest-ce2f414b4fd7/)
    - cpyress [[0]](https://www.cypress.io/features)
    - testing [[0]](https://docs.cypress.io/examples/examples/recipes.html#Testing-the-DOM)[[1]](https://markpollmann.com/testing-react-applications)
# Underlying Functionality
```
curl -X POST --data @aws-auth-data.json \
-H 'X-Amz-Target: AWSCognitoIdentityProviderService.SignUp' \
-H 'Content-Type: application/x-amz-json-1.1' \
https://cognito-idp.us-east-1.amazonaws.com/

aws-auth-data.json:
{
"ClientId": "string",
"Password": "string",
"SecretHash": "string",
"UserAttributes": [
    {
        "Name": "string",
        "Value": "string"
    }
],
"Username": "string",
"ValidationData": [
    {
        "Name": "string",
        "Value": "string"
    }
]
}
```
Where secrethash:
`Base64(HMAC_SHA256("Client Secret Key", "Username"+"Client Id"))`
[Computing SecretHash Values](https://docs.aws.amazon.com/cognito/latest/developerguide/signing-up-users-in-your-app.html#cognito-user-pools-computing-secret-hash)
- [Using Access Token](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-invoke-api-integrated-with-cognito-user-pool.html):
    - Sign up a first-time user to a specified user pool.
    - Sign in a user to the user pool.
    - Get the user's identity token.
    - Call API methods that are configured with a user pool authorizer, and supply the unexpired token in the Authorization header or another header of your choosing.
When the token expires, repeat steps 2–4. Identity tokens provisioned by Amazon Cognito expire within an hour.
- https://aws-amplify.github.io/docs/js/authentication