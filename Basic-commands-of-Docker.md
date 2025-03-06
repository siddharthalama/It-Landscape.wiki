# Commands
1
### docker run:

Function: Starts a new container based on a specified image.

Usage: docker run [OPTIONS] IMAGE [COMMAND] [ARG...]

    Example: docker run -it ubuntu bash

This command starts a new container based on the Ubuntu image and opens an interactive bash shell within that container.

### docker build:

Function: Builds a Docker image from a Dockerfile.

Usage: docker build [OPTIONS] PATH | URL | -

    Example: docker build -t myapp .

This command builds a Docker image with the tag 'myapp' from the current directory where the Dockerfile is located.

### docker ps:

Function: Displays information about active containers.

Usage: docker ps [OPTIONS]

    Example: docker ps -a

This command lists all active containers, including their IDs, names, statuses, and other details.

### docker images:

Function: Displays a list of all available Docker images on the system.

Usage: docker images [OPTIONS] [REPOSITORY[:TAG]]

    Example: docker images

This command shows a list of all installed Docker images, including their repository, tag, ID, and size.