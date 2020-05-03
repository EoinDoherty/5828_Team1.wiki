Our unit and integration tests are written using pytest, and our acceptance tests are written using python and selenium. CircleCI runs our pytest suite on every push to the remote repository and on every pull request. The acceptance tests need to be run locally since web browsers do not seem to work with CircleCI's testing containers. CircleCI is set up to deploy every commit to master only if that commit passes all tests. The status of our build and tests can be found [here](https://app.circleci.com/pipelines/github/EoinDoherty/5828_Team1).

## Unit Tests
### Structure
All tests are placed in the same directory as the code they test. This makes it easier to mock imports. The following is a listing of the various testing files in our repo.

* [/app/auth/test_authentication.py](https://github.com/EoinDoherty/5828_Team1/blob/master/app/auth/test_authentication.py): tests login and signup functionality; contains database mocks
* [/app/auth/test_user.py](https://github.com/EoinDoherty/5828_Team1/blob/master/app/auth/test_user.py): tests the creating a user object from a database record
* [/app/posts/post_management.py](https://github.com/EoinDoherty/5828_Team1/blob/master/app/posts/test_post_management.py): tests journal entry CRUD operations including searching, tagging, and image upload; contains database mocks

## Integration Tests
* [integration_test.py](https://github.com/EoinDoherty/5828_Team1/blob/master/integration_test.py): tests API endpoints for login, signup, and post manipulation. These tests do not mock the database, so they will take longer to run but are more thorough/realistic.

## Acceptance Tests
* [/Acceptance test/acceptance.py](https://github.com/EoinDoherty/5828_Team1/blob/master/Acceptance%20test/acceptance.py): tests full stack behavior by simulating login, signup, and post manipulation.