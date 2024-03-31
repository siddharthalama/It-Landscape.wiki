docker run:

Functie: Start een nieuwe container gebaseerd op een opgegeven image.
Gebruik: docker run [OPTIONS] IMAGE [COMMAND] [ARG...]
Voorbeeld: docker run -it ubuntu bash
Dit commando start een nieuwe container gebaseerd op het Ubuntu-image en opent een interactieve bash-shell binnen die container.

docker build:

Functie: Bouwt een Docker-image vanuit een Dockerfile.
Gebruik: docker build [OPTIONS] PATH | URL | -
Voorbeeld: docker build -t myapp .
Dit commando bouwt een Docker-image met de tag 'myapp' vanuit de huidige directory waarin de Dockerfile zich bevindt.

docker ps:

Functie: Toont informatie over actieve containers.
Gebruik: docker ps [OPTIONS]
Voorbeeld: docker ps -a
Dit commando toont een lijst van alle actieve containers, inclusief hun ID's, namen, statussen en andere details.

docker images:

Functie: Toont een lijst van alle beschikbare Docker-images op het systeem.
Gebruik: docker images [OPTIONS] [REPOSITORY[:TAG]]
Voorbeeld: docker images
Dit commando toont een lijst van alle geïnstalleerde Docker-images, inclusief hun repository, tag, ID en grootte.