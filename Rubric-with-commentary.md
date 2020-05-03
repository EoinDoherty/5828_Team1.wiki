**Rubric:**

1. **Web application** - basic form/ Reporting - Clients can send add, update, delete and search requests to our frontend service. The files containing this component are
[frontend/src/Auth.js](https://github.com/EoinDoherty/5828_Team1/blob/master/frontend/src/Auth.js)<br>
[frontend/src/Editor.js](https://github.com/EoinDoherty/5828_Team1/blob/master/frontend/src/Editor.js)<br>[frontend/src/Home.js](https://github.com/EoinDoherty/5828_Team1/blob/master/frontend/src/Home.js)<br>

2. **Data Collection** - In our project, we are collecting user data using text forms. We have collected data like Title, Tags, Images, Blog content and user details These data sources lay the foundation of our project as all the analysis is done on these data sources.The files include<br>
[frontend/src/Auth.js](https://github.com/EoinDoherty/5828_Team1/blob/master/frontend/src/Auth.js)<br>
[frontend/src/Editor.js](https://github.com/EoinDoherty/5828_Team1/blob/master/frontend/src/Editor.js)<br>[frontend/src/Home.js](https://github.com/EoinDoherty/5828_Team1/blob/master/frontend/src/Home.js)<br>
[app/posts/post_management.py](https://github.com/EoinDoherty/5828_Team1/blob/master/app/posts/post_management.py)<br>


3. **Data Analyzer** - We have utilized the simplified text processing package “TextBlob” that enables us to perform sentiment analysis on the content written by a user in his/her post. The textblob provides a simple API to perform Natural Language processing tasks such as part-of-speech tagging, noun phrase extraction, sentiment analysis, etc. The textblob package helps calculate the polarity of sentences using which we conclude the user’s mood to be either positive, negative, or neutral. Code can be found at <br>
[app/textblob.py](https://github.com/EoinDoherty/5828_Team1/blob/master/app/textblob.py)<br>
[app/posts/post_management.py](https://github.com/EoinDoherty/5828_Team1/blob/master/app/posts/post_management.py)<br>

4. **Unit tests** -  We have performed unit tests for each and every component of our project. The components involve login, user creation, database, and post-management. The files involving unit test are<br>
[test_db.py](https://github.com/EoinDoherty/5828_Team1/blob/master/app/test_db.py)<br>
[test_post_management.py](https://github.com/EoinDoherty/5828_Team1/blob/master/app/posts/test_post_management.py)<br>
[test_user.py](https://github.com/EoinDoherty/5828_Team1/blob/master/app/auth/test_user.py)<br>
[test_authentication.py](https://github.com/EoinDoherty/5828_Team1/blob/master/app/auth/test_authentication.py)<br>

5. **Data Persistence/Datastore** - The data persistence component is done using MongoDB Atlas. MongoDB Atlas is relatively easy to configure and it is a fully functional cloud database that integrates well with our production environment - GCP. We have a separate connection URL to access our Mongodb Atlas/Compass and we have done our configuration in files such as [db.py](https://github.com/EoinDoherty/5828_Team1/blob/master/app/db.py), [authentication.py](https://github.com/EoinDoherty/5828_Team1/blob/master/app/auth/authentication.py) and [post_management.py](https://github.com/EoinDoherty/5828_Team1/blob/master/app/posts/post_management.py). We have a separate config.json file that contains sensitive information of the admin privileges we use to access our database.


6. **REST APIs** - In our project REST Calls are made to collect data from the users and store the data in our data store. In total, we have made 11 API calls. Each API call performs a specific function which includes functions like creating a new user, authenticating the user, creating a new blog post, editing a blog post, etc. The front end application acts as a client for us.
This can be found in [posts/routes.py](https://github.com/EoinDoherty/5828_Team1/blob/master/app/posts/routes.py) and [auth/routes.py](https://github.com/EoinDoherty/5828_Team1/blob/master/app/auth/routes.py)  which acts as our server. [/src/Auth.js](https://github.com/EoinDoherty/5828_Team1/blob/master/frontend/src/Auth.js),[src/Home.js](https://github.com/EoinDoherty/5828_Team1/blob/master/frontend/src/Home.js) and [src/Editor.js](https://github.com/EoinDoherty/5828_Team1/blob/master/frontend/src/Editor.js) act as our client.


7. **Product environment** - We have deployed our entire application to the Google Cloud Platform. Our deployment is done through the App Engine. The configuration can be found at [app.yaml](https://github.com/EoinDoherty/5828_Team1/blob/master/app.yaml) and [requirements.txt](https://github.com/EoinDoherty/5828_Team1/blob/master/requirements.txt).

8. **Integration tests** - Simulated end to end integration tests that checks if a new username is created, login through JWT tokens, displaying of welcome message to the new user, creating a new post, list all posts pertaining to that user, delete the post - [integration_test.py](https://github.com/EoinDoherty/5828_Team1/blob/master/integration_test.py)

9. **Using mock objects or test doubles** -  Tests journal entry CRUD operations including searching, tagging, and image upload; contains database mocks:  [test_post_management.py](https://github.com/EoinDoherty/5828_Team1/blob/master/app/posts/test_post_management.py)

10. **Continuous Integration** -  Configured CircleCI in our GitHub repository to facilitate continuous integration and deployment - [/.circleci/config.yml](https://github.com/EoinDoherty/5828_Team1/blob/master/.circleci/config.yml)

![CI/CD 1](https://github.com/EoinDoherty/5828_Team1/blob/master/archives/CI:CD%20-1.png)
![CI/CD 2](https://github.com/EoinDoherty/5828_Team1/blob/master/archives/CI:CD%20-%202.png)


11. **Production monitoring/ Instrumenting** - Elasticsearch/ Logstash/ Kibana stack to monitor the client requests coming into our application - [logstash.conf](https://github.com/EoinDoherty/5828_Team1/blob/master/logstash.conf)

![ELK](https://github.com/EoinDoherty/5828_Team1/blob/master/archives/ELK%20-%20kibana%20output.png)

12. **Acceptance test** -  Tests full-stack behavior by simulating login, signup, and post manipulation. We have used selenium for performing end to end testing our application. It mocks a user performing beta testing on the client-side before accepting the product : [/Acceptance test/acceptance.py](https://github.com/EoinDoherty/5828_Team1/blob/master/Acceptance%20test/acceptance.py)

13. **Event Collaboration/Messaging** - Our application is designed in such a way that it doesn’t require event collaboration or a messaging queue! 

14. **Continuous delivery** - Configured CircleCI in our GitHub repository to facilitate continuous integration and deployment. Automatic deployment of the application is made to the Google App Engine when branches/changes are merged to Master : [/.circleci/config.yml](https://github.com/EoinDoherty/5828_Team1/blob/master/.circleci/config.yml)

