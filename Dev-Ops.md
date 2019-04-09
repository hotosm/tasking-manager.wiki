# Docker

## Creating a local PostGIS database with Docker

If you're not able to connect to an existing tasking-manager DB, the project ships a Dockerfile that will allow you to run PostGIS locally as follows.

### Dependencies

Following must be available locally:

* [Docker CE](https://www.docker.com/community-edition#/download)

### Build & Run the PostGIS dockerfile

1. From the root of the project:

`
docker build -t tasking-manager-db ./devops/docker/postgis
` 

2. The image should be downloaded and build locally.  Once complete you should see it listed, with

`
docker images
` 

3. You can now run the image (this will run PostGIS in a docker container, with port 5432 mapped to localhost):

`
docker run -d -p 5432:5432 tasking-manager-db
`

4.  Confirm the image is running successfully:

`
docker ps
`

5. Finally you can set your env variable to point at your containerised DB:

`
export TM_DB=postgresql://hottm:hottm@localhost/tasking-manager
`

6.  Refer to the rest of the instructions in the README to setup the DB and run the app

# Non-Docker

## Creating the PostGIS database

It may be the case you would like to set up the database without using Docker for one reason or another. This provides you with a set of commands to create the database and export the database address to allow you to dive into server development.

### Dependencies

First, ensure that Postgresql and PostGIS are installed and running on your computer.

### Create the database user and database

Assuming you have sudo access and the unix Postgresql owner is `postgres`:

```
$ sudo -u postgres psql
$ CREATE USER "hottm" PASSWORD 'hottm';
$ CREATE DATABASE "tasking-manager" OWNER "hottm";
$ \c "tasking-manager";
$ CREATE EXTENSION postgis;
```

Finally, add the environmental variables to `tasking-manager.env` access the database:
 
```
POSTGRES_DB=tasking-manager
POSTGRES_USER=hottm
POSTGRES_PASSWORD=hottm
POSTGRES_ENDPOINT=localhost
```

`
export TM_DB=postgresql://hottm:hottm@localhost/tasking-manager
`

### Use an existing data dump

- Access the dump from `/tests/database/tasking-manager.sql`
- `createdb tasking-manager -o <postgres_username>`
- `psql tasking-manager < tasking-manager.sql`
- Adjust `tasking-manager.env` values

```
POSTGRES_DB=tasking-manager
POSTGRES_USER=database-user-name
POSTGRES_PASSWORD=database-user-password
POSTGRES_ENDPOINT=localhost
```

Make sure you're an admin in your local DB, so that you can create projects. You can do this with:

`psql -d tasking_manager -c "UPDATE users set role = 1 where username = '<osm_username>'" UPDATE 1`