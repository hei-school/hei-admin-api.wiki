We use the [Test-driven development (TDD)](https://en.wikipedia.org/wiki/Test-driven_development) process during development. To meet this process, you must ensure that the integration tests (IT) pass both locally and in CI.

All environment variables that should be configured are found in [src/main/resources/application.properties](https://github.com/hei-school/hei-admin-api/blob/dev/src/main/resources/application.properties).

## Cognito

* Actually, only Pro version of Localstack provides automatically authentication token used during tests (related to [#10](https://github.com/hei-school/hei-admin-api/issues/10)). In that case, we should set manually the `test.aws.cognito.idToken` variable and its value. This value can be obtained by the following process :

Authenticate as "test+ryan@hei.school" in : [HEI Admin UI](https://dev.admin.hei.school) (Contact us to contact@hei.school for password)
![image](https://user-images.githubusercontent.com/88628732/154954195-6ca1f659-c11a-4f49-a563-35ceb061dec2.png)
Once successfully authenticated, follow these steps : 
1. Open your browser's developer's tools
2. Go to the "Application" section
3. Go to "Storage > Session Storage"
4. Copy the bearer value

![Cognito Token](https://user-images.githubusercontent.com/88628732/154959534-5e402014-bb65-4ac0-a19f-227627176d78.png)

**Note : An authentication token expires every 24 hours**

* Contact us to contact@hei.school for `aws.cognito.userPool.id`

## Sentry 
It's an open-source error tracking with full stacktraces & asynchronous context ([https://sentry.io](https://sentry.io)).
* Our default sentry environment (`env`) is "dev"
* Contact us to contact@hei.school to get our Sentry DSN (`sentry.dsn`) value.
