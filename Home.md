# Welcome to the api-server wiki!

## Code

### app/
This folder contains one file "main.go" which is the code written in Go for our basic api server.
The functions inside are : 
#### **main()**: 
  
  The function that is launch when the binary is executed, which define 2 endpoints with their associated functions and then launch the http server by listening on port 4200 for incoming requests.

  The endpoint "/ready" when accessed by a client is triggering the function **get_status()**.

  The endpoint "/{param}" when accessed by a client is triggering the function **getWord2Number(_param_)**, with _param_ a word/phrase pass by the client.

#### **get_status()**:

  This functions simply return a JSON object to inform the state of the application (if it is running or not).

#### **getWord2Number(param)**:
  This function is calling the function word2Number() with the parameter _param_ that were pass in the endpoint "/{param}".

#### **word2Number(param)**:

  This function is returning the equivalent of a word or phrase in numbers. For example, abcd => 1234, Dad => 414, Cat2Cat => 312023120.

### kube/
This folder contains the Kubernetes configuration to deploy containers using the image of our api server.
#### deployment.yml
Defines a deployment of a container using the Docker image containing the api server, with a replica set of 2 pods. 

#### service.yml
Defines a loadbalancer to evenly distribute traffic coming form port 80 to both pods on their port 4200.

### Dockerfile
Define the image that we'll use to create our pods.
The image is base on golang:1.18-alpine which is a very basic linux image that support Go. The Dockerfile is describing the step to build our image by creating a folder where to compile our code to produce a binary that is launch on port 4200.

### .github/workflows
This folder contains the GitHub Action that are execute whenever a commit with a new tag is push to master.

#### build
It will execute a single job, _build_, that is going to create the Docker image and push it to Docker hub under my Dockerhub account. It will also applied a version to the newly created image, the version will be the same as the one written in the committed tag. Hence, it is important to respect the convention for the tag pushed on master.

## Next Steps
### Add a DB
Implement a DB to track the history of calls made to the api server.
#### steps
* Create the DB schema
* Create a deployment in k8s
* Create a function so the api server can write in the DB.

### Add test suite
Add jobs to the CI to make a test suite of the api server and the DB.
#### steps
* Make a test script for each endpoints
* Make a script for the DB
* Make a job in the CI to call the scripts