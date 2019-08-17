# Using Lambda/Go
- golang aws-sdk docs [[0]](https://docs.aws.amazon.com/sdk-for-go/api/)
- lambda function handler in go:
    - [[0]](https://docs.aws.amazon.com/lambda/latest/dg/go-programming-model-handler-types.htmlhttps://github.com/dwright20/go-crud-aws/blob/master/LambdaFunctions/AppFunctions/main.go)
    - [[1]](https://github.com/pstrzalk/foosball/blob/master/GetMatches/main.go)
    - start here [[2]](https://github.com/freddygv/yachtbot/blob/master/updater/cmd/updater.go)
    - [[3]](https://github.com/dg0223/golang-practice/blob/master/rds_dbdetails-copy/main.go)

# Lambda/Go/RDS
- configure lambda functions to access rds [[0]](https://docs.aws.amazon.com/lambda/latest/dg/vpc-rds.html)
- supported gateway response types [[1]](https://docs.aws.amazon.com/apigateway/latest/developerguide/supported-gateway-response-types.html)

# Lambda/Go/Postgres
- golang sql [[0]](https://golang.org/pkg/database/sql/)
- using go with postgresql [[0]](https://www.calhoun.io/how-to-install-postgresql-9-6-on-mac-os-x/)

# Architecture
- sensitive data can be stored as env variables to be decrypted at runtime [[0]](https://docs.aws.amazon.com/lambda/latest/dg/env_variables.html)
- can use aws layers to manage dependencies [[0]](
https://medium.com/nordcloud-engineering/how-to-build-pluggable-golang-application-and-benefit-from-aws-lambda-layers-154c8117df9b)
# Testing
- lambda functions can be invoked locally for testing [[0]](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-using-invoke.html)
- api gateway can be started locally [[0]](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-using-start-api.html)
-generate test payloads for testing against aws services [[0]](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-using-generate-event.html)
- can debug golang functions inside vscode [[0]](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-using-debugging-golang.html)
- passing args into debug [[0]](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-using-debugging-additional-arguments.html)
- can configure local endpoint for automated testing [[0]](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-using-automated-tests.html)
- [[0]](https://github.com/vrealzhou/lambda-local/blob/35047d464a5c5f7832c407b8ff3713df8fbc29ff/test/invoke/invoke_test.go)