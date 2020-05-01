## _What design decisions have you made?_

* Our system will store user information, blog posts, and other resources in a MongoDB instance hosted by MongoDB Atlas. Since each blog post is a document, Mongo’s document-based data model works well.<br>
* We decided on using Python’s Flask to build our REST API on account of it being a micro-framework that is easy to use. Flask can be used for minimalistic web applications such as ours and it requires very little boilerplate code for getting a simple application running.<br>
* Our react based frontend will query that API to generate interactive pages for the user.<br>



![Architecture Diagram](https://github.com/EoinDoherty/5828_Team1/blob/master/Software%20Engineering%20-%20Architecture.png)
