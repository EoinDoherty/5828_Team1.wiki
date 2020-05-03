## _What design decisions have you made?_

* Our system stores user information, blog posts, and other resources in a MongoDB instance hosted by MongoDB Atlas. Since each blog post is a document, Mongo’s document-based data model works well.<br>
* We used Python’s Flask to build our REST API on account of it being a micro-framework that is easy to use. Flask can be used for minimalistic web applications such as ours and it requires very little boilerplate code for getting a simple application running.<br>
* Our react based frontend queried that API to generate interactive pages for the user.<br>
* We implemented security and authentication on user login through Json web tokens. Json web tokens helped  authenticate to our APIs, and the required userid was returned using which we queried the posts relevant to that user. Additionally JWT is lightweight and can be sent through a POST parameter. <br>
* Our data analyzer consists of the simplified text processing package “TextBlob” that enables us to perform sentiment analysis on the content written by a user in his/her post. The textblob provides a simple API to perform Natural Language processing tasks such as parts-of-speech tagging, noun phrase extraction, sentiment analysis etc. The textblob package helps calculate the polarity of sentences using which we conclude the user’s mood to be either positive, negative or neural.<br>
* We deployed our entire application to Google App Engine and we ran our backend using Gunicorn - a web server gateway interface<br>
* Additionally we used the Elasticsearch Logstash and Kibana stack to log and monitor our application requests. ELK is a good tool to monitor suspicious activity<br>
* We used CircleCI for continuous integration and deployment of our application and hosted our CI/CD tool on GitHub. So each time we merged a pull request , CI/CD helped build our application and deploy the app to GCP. <br>





![Architecture Diagram](https://github.com/EoinDoherty/5828_Team1/blob/master/Software%20Engineering%20-%20Architecture.png)
