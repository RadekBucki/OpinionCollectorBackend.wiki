# Configure Docker database with prepared schema

## Prerequisites

* Docker Desktop installed and working (https://www.docker.com/products/docker-desktop)
* Repository cloned

## Steps

1. Run `run.sh` script in `./run` directory.
2. Follow the instructions:

* Enter name for docker image (if you want to choose default name press ENTER - recommended).
* Enter name for docker container (if you want to choose default name press ENTER - recommended).
* Enter username and password for new database (it will be used to login).
* When process of building docker is finished - check if new container is running on Docker Desktop.

3. Go to `application.yml` and add username and password (the same as you entered to create database) into
   fields `spring.datasource.username` and `spring.datasource.password`.
4. Build app using `mvn clean install`.
5. Run app using your default IDE run configuration.
6. When application starts you can execute `resources/init.sql` script which inserts some sample data into each table.

## Notes

* Hibernate Database Schema:

  <img height="600" src="images/hibernateSchema.png" width="600" alt="schema"/>

## Troubleshooting
* Ad steps 1 - remember to use unix system or WSL on Windows
* If you have this: `./run.sh: line 2: $'\r': command not found` try to remove second line in run.sh