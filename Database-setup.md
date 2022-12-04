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
* If you have this: `./run.sh: line 2: $'\r': command not found` 

try to remove second line in run.sh

* If you have problem with connection to database probably you have somethin else on port 5432

Update port mapping in:

**run/setup_database.sh:29**
* from:    `-p 5432:5432 "$docker_image_name"`
* to  :    `-p 5002:5432 "$docker_image_name"`

and **src/main/resources/application.yml:7**
* from:    `url: jdbc:postgresql://localhost:5432/opinioncollector`
* to  :    `url: jdbc:postgresql://localhost:5002/opinioncollector`

Remember to not push this changes to repository, bacause this is only your local fix. You can add this files to `.git/info/exclude` (private .gitignore to don'f forget about it)

.sh file not found:
use commend soudo bash fileName.sh

Docker command not found:
on your WSL you have to set default one on the distro you want to use for docker desktop
for me it was Ubuntu: wsl --set-default Ubuntu
for more info refer to: (https://docs.docker.com/desktop/windows/wsl/#enabling-docker-support-in-wsl-2-distros)