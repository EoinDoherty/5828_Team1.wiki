Our unit tests are written using pytest. CircleCI runs our test suite on every push to the remote repository and on every pull request. CircleCI is set up to deploy every commit to master only if that commit passes all tests. The status of our build and tests can be found [here](https://app.circleci.com/pipelines/github/EoinDoherty/5828_Team1).

## Structure
All tests are placed in the same directory as the code they test. This makes it easier to mock imports. The following is a listing of the various testing files in our repo.

* [/app/auth/test_authentication.py](https://github.com/EoinDoherty/5828_Team1/blob/master/app/auth/test_authentication.py): tests login and signup functionality; contains database mocks
* [/app/auth/test_user.py](https://github.com/EoinDoherty/5828_Team1/blob/master/app/auth/test_user.py): tests the creating a user object from a database record
* [/app/posts/post_management.py](https://github.com/EoinDoherty/5828_Team1/blob/master/app/posts/test_post_management.py): tests journal entry CRUD operations including searching, tagging, and image upload; contains database mocks