To run these services, you need:

install on the system have Docker and the Docker-Compose utility.

run command in terminal

    docker-compose up -d

In case of problems with Docker-Compose installed via the system's package manager, you can install docker-compose in a Python virtual environment:

    pip install docker-compose

In order to run the module locally, you need:

If the module was cloned from the repository, you need to create a virtual environment

    python3.9 -m venv .venv

and install dependencies (command for installation will be added later)

Activate Python virtual environment

    source .venv/bin/activate

Run module

    python -m app

If there are errors with the launch of Redis, mongodb, etc., you need to check for the presence of an .env file and, if it is missing, execute

    sudo cp .env.example .env

If you need to install dependencies for an existing module (microservice), then you need to use the command

    pip install -r requirements.txt --extra-index-url http://pypi:zURsnxpa7uge5w4F@5.53.125.17:8080 --trusted-host 5.53.125.17

This is due to the fact that some certain versions of the libraries are on local ITMO servers
