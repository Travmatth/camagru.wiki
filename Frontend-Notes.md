# APIManager
## Abstract over network requests
- AWS Amplify JS Docs[[0]](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-using-start-api.html)
- from JS, use 'aws-amplyify'.API.Get to call lambda:
    - [docs](https://aws-amplify.github.io/docs/js/api#custom-request-headers)
    - [configure amplify](https://github.com/aws-amplify/amplify-js/issues/446#issuecomment-474113911)
# S3
## Manage image resources
- Use to store uploaded images
- configure in amplify [[0]](https://aws-amplify.github.io/docs/js/storage)
- allow user to access own folder in bucket - can either create a bucket policy or cognito user inline policy? [[0]](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_examples_s3_cognito-bucket.html)[[1]](https://docs.aws.amazon.com/cognito/latest/developerguide/iam-roles.html)[[2]](https://medium.com/@inishant/access-to-user-level-folders-using-amazon-s3-and-cognito-469e80dce4c6)
- foldername == [hashID](https://hashids.org/go/)
- when use adds a friend, add that users hashid to allowed resources
- when a user removes a friend, remove hashid from resources
- use golang s3 sdk to update bucket policies:
https://github.com/aws/aws-sdk-go/blob/master/service/s3/api.go#L5770
- allow CORS [[0]](https://docs.aws.amazon.com/AmazonS3/latest/user-guide/add-cors-configuration.html)

# Testing
- mock user within tests [[0]](https://lumigo.io/blog/sftt-2-using-cognito-in-serverless-integration-testing/)[[1]](https://stackoverflow.com/questions/41404878/aws-cognito-test-environment)[[2]](https://www.mtmckenna.com/posts/2019/01/05/working-locally-with-cognito)
- e2e testing [[0]](https://blog.logrocket.com/end-to-end-testing-react-apps-with-puppeteer-and-jest-ce2f414b4fd7/)
    - cpyress [[0]](https://www.cypress.io/features)
    - testing [[0]](https://docs.cypress.io/examples/examples/recipes.html#Testing-the-DOM)[[1]](https://markpollmann.com/testing-react-applications)