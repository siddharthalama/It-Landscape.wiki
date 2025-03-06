# What is Docker Compose?
1
Docker Compose is a tool for managing multiple Docker containers as a single application service. You define your services and their configurations in a YAML file called `docker-compose.yml`. With a single command, such as docker-compose up, you start all the containers, and Docker Compose ensures they work together as a unified system. This makes it easy to develop, test, and deploy complex applications with multiple services.
## IT Landscape Docker Compose example
In this repository you can find a very basic example of a NodeJS backend that is listening to port 3000 using Express. On `GET` requests it will return a value from a connected MongoDB. On a `POST` request, it will update the value in the MongoDB with something else.

### Docker Compose
There is a `docker-compose.yml` included in the root of the project. This file will start a MongoDB and a NodeJS backend together.

To start up the stack, run the following command:

    docker-compose up --build

To stop the stack, run the following command:

    docker-compose down