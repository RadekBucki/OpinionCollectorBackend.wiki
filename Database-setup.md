# Configure Docker database with prepared schema

## Prerequisites

* Docker Desktop installed and working (https://www.docker.com/products/docker-desktop)
* Repository cloned

## Steps

1. Run `run.sh` script in `./run` directory.
2. Follow the instructions:

* If it is your first installation enter _n_. Otherwise enter _y_ and jump to step _3_.
* Enter name for docker image (if you want to choose default name press ENTER - recommended).
* Enter name for docker container (if you want to choose default name press ENTER - recommended).
* Enter username and password for new database (it will be used to login).
* When process of building docker is finished - check if new container is running on Docker Desktop.

3. Go to `application.yml` and add username and password (the same as you entered to create database) into
   fields `spring.datasource.username` and `spring.datasource.password`.
4. Build JAR file using `mvn clean install`.
5. When build is done remove previously added values from `application.yml` (recommended step to avoid pushing these
   credentials accidentally into remote repository).
6. Find JAR file in `target` directory, copy its absolute path and enter it into correct place in script (prompt should
   be visible).
7. When application starts you can execute `resources/init.sql` script which inserts some sample data into each table.

## Notes

* Hibernate Database Schema:

  <img height="600" src="images/hibernateSchema.png" width="600" alt="schema"/>

## Troubleshooting
* Ad steps 1 - remember to use unix system or WSL on Windows
* If you have this: `./run.sh: line 2: $'\r': command not found` try to remove second line in run.sh