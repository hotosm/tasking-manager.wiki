# Docker

## Creating a local PostGIS database with Docker

If you're not able to connect to an existing tasking-manager DB, the project ships a Dockerfile that will allow you to run PostGIS locally as follows.

### Dependencies

Following must be available locally:

* [Docker CE](https://www.docker.com/community-edition#/download)

### Build & Run the PostGIS dockerfile

1. From the root of the project:
    1. `docker build -t tasking-manager-db ./devops/postgis` 
2. The image should be downloaded and build locally.  Once complete you should see it listed by doing:
    1. `docker images` 