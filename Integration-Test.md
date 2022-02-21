We use the [Test-driven development (TDD)](https://en.wikipedia.org/wiki/Test-driven_development) process during development. To meet this process, you must ensure that the integration tests (IT) pass both locally and in CI.

All environment variables that should be configured to run successfully all tests are found in [src/main/resources/application.properties](https://github.com/hei-school/hei-admin-api/blob/dev/src/main/resources/application.properties).

## Cognito
Actually, related to [#10](https://github.com/hei-school/hei-admin-api/issues/10), only Pro version of Localstack provides automatically authentication token used during tests. In that case, we should set manually the **test_aws_cognito_idToken** variable and its value. This value can be obtained by the following process :

* Authenticate as "test+ryan@hei.school" in : [HEI Admin UI](https://dev.admin.hei.school) (You can contact us to contact@hei.school for password)
![image](https://user-images.githubusercontent.com/88628732/154954195-6ca1f659-c11a-4f49-a563-35ceb061dec2.png)
* Once successfully authenticated, follow these steps : 
1. Open your browser's developer's tools
2. Go to the Network section
3. Go the Headers section
4. Copy the authorization value with the prefix "Bearer"

![Cognito Token](https://user-images.githubusercontent.com/88628732/154957175-1b2781c3-fb95-4c37-b7eb-4293bbd18f6d.png)

**Note : An authentication token expires every 24 hours**

## Sentry 
It's an open-source error tracking with full stacktraces & asynchronous context ([https://sentry.io](https://sentry.io)).
* Our default sentry environment is "dev"
* Contact us to contact@hei.school to get our Sentry DSN value.
