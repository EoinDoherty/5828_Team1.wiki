These progress reports are included in the iteration planning page, but I have given them their own page here as well.

## Iteration 1
We have set up a repository for the project and discussed design details.

## Iteration 2
We have set up a basic flask app on Google App Engine. We do not have any tests set up because our code base is very basic. We also used this iteration to plan out our project and tech stack.

## Iteration 3
We have set up form based login and sign up with our flask backend. We also connected our backend to a MongoDB instance. We plan on using react for our frontend, so these forms will have to be refactored in the future. We currently have 5 tests passing, all for the python backend. All tests are passing.

## Iteration 4
We are still setting up the frontend, so all of our tests cover our backend code. We currently have 5 test files all relating to authentication. Our frontend is a single page react app, so we will set up a node.js based testing workflow for some of the more complicated components. Currently, our frontend is made up of react templates; we will swap out these templates with our own code as we progress. We have restructured our project to decouple the frontend from the backend. The frontend will only interact with the backend through a REST API. Authentication will have to be rewritten to accommodate this. All tests are passing.

## Iteration 5
The backend has been converted mostly to a REST server. Authentication uses JWT tokens, and our app engine serves a single page react app by default. We have also set up a basic ELK log monitoring stack. Existing login tests have been refactored to test the JWT architecture, but no new tests have been written for front or back end. All tests are passing.

## Iteration 6
The backend now has endpoints for creating, reading, updating, and deleting user created posts. The frontend has some basic functionality to support this. After logging in, the user will be directed to a home page which shows their posts and gives them the option of editing a post or creating a new one. Either option opens a simple text editor which can be used to view or edit a post. Right now, posts are plain text only, but we are working on incorporating images. Python tests were added for post CRUD operations. All tests are passing.

## Iteration 7
The website now supports image upload and post tagging. Users can also search for posts using keywords in the post title or body. Clicking on a tag will open up a search screen showing other posts made by the user containing the same tag. Styling improvements were also made to the frontend. All tests are passing.

## Iteration 8
We put the finishing touches on the project by adding integration and acceptance tests (see the [testing page](https://github.com/EoinDoherty/5828_Team1/wiki/Testing) for more information). We also added sentiment analysis to the backend. Each new post will be analyzed and tagged as either positive, negative, or neutral. The sentiment of the post is then added as a tag which is viewable and deletable from the frontend. All tests are passing.