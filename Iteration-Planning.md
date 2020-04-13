This page contains planning details and iteration retrospectives for each week.

## Testing and General Workflow

Contributors should run both test suites before pushing their code. Once code is pushed to our repo, CircleCI runs the test suites and marks each update as passing or failing. Builds will be marked as failing if tests have been written for functionality that has not been implemented, so we will write tests as new functionality is implemented.

## All Iterations

![Project burndown chart](https://i.imgur.com/nzBk3T1.png)

For each (weekly) iteration, we would like to have a velocity of 20. We estimate that we could finish the project in 6 iterations given this weekly velocity. The projected velocity of each iteration depends on the velocity of the previous iteration.

## Iteration 2

Projected Velocity: 20

Actual velocity: 23

Required number of iterations: 6

![Iteration 2 burndown chart](https://i.imgur.com/DrmeCzs.png)

**Progress:** We have set up a basic flask app on Google App Engine. We do not have any tests set up because our code base is very basic. We also used this iteration to plan out our project and tech stack.

## Iteration 3

NOTE: This iteration includes spring break.

Projected Velocity: 23

Actual Velocity: 8

Required number of iterations: 6

![Iteration 3 burndown chart](https://i.imgur.com/YqSi00R.png)

**Progress:** We have set up form based login and sign up with our flask backend. We also connected our backend to a MongoDB instance. We plan on using react for our frontend, so these forms will have to be refactored in the future. We currently have 5 tests passing, all for the python backend. All tests are passing.

## Iteration 4

Projected Velocity: 8

Actual Velocity: 12

Required number of iterations: 5

![Iteration 4 burndown chart](https://i.imgur.com/eoXZXm8.png)

**Progress:** We are still setting up the frontend, so all of our tests cover our backend code. We currently have 5 test files all relating to authentication. Our frontend is a single page react app, so we will set up a node.js based testing workflow for some of the more complicated components. Currently, our frontend is made up of react templates; we will swap out these templates with our own code as we progress. We have restructured our project to decouple the frontend from the backend. The frontend will only interact with the backend through a REST API. Authentication will have to be rewritten to accommodate this. All tests are passing.

## Iteration 5

Projected Velocity: 12

Actual Velocity: 8

Required number of iterations: 4

![Iteration 5 burndown chart](https://i.imgur.com/tbChaM4.png)

**Progress:** The backend has been converted mostly to a REST server. Authentication uses JWT tokens, and our app engine serves a single page react app by default. We have also set up a basic ELK log monitoring stack. Existing login tests have been refactored to test the JWT architecture, but no new tests have been written for front or back end. All tests are passing.