# What is a Dockerfile and how is it used to create Docker images?
1
A Dockerfile is a text file that contains instructions for building a Docker image. It is used to specify how a Docker image should be constructed, including which base image to use, which files to copy, which commands to run, and so on. Using a Dockerfile, developers can create Docker images for their applications and services in a repeatable and consistent manner.

## IT Landscape Docker example
In this repository you can find a very basic example of a NodeJS backend that is listening to port 3000 using Express. You can start up the backend by installing the dependencies and running the `npm start` script:

    npm install
    npm run start
### Docker
However, there is also a Dockerfile included, which allows you to build a Docker image and run it anywhere! To build the Dockerfile into a Docker image, you need to execute the docker build command:

    docker build -t simple-nodejs-server .
After building the Docker image, you can start it up by using the following command:

    docker run -p 3000:3000 simple-nodejs-server
When the container is running, you can navigate to `http://localhost:3000` to check that the server is running.