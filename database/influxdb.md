> [Learning](../README.md)>[Databases](./README.md)>InfluxDB

# ![logo](../logo/influxdbLogo.png) InfluxDB
## Introduction
This tutorial explains how to configure and execute InfluxDB, a time series database.

## Pre-requisites
- Debian environment installed and configured.
    - [Running Debian in a Windows Host.](../virtualization/WindowsSubsystemForLinux.md?ref_type=heads)
- [Docker installed and configured.](../virtualization/docker-on-debian.md?ref_type=heads)

## Configuring InfluxDB to run with Docker

1. Login with your user.
2. Go to your home directory.
    `cd`. If are you in ambient Mackleaps/debian  create in the folder `/TEMP/<youruser>/`
3. Create a influxdb directory.
    `mkdir influxdb`
4. Access the directory.
    `cd influxdb`
5. Create a file named `docker-compose.yml` and add the following content:
    `touch docker-compose.yml`
    ```yml
    services:
        influxdb:
            image: influxdb:2.7
            container_name: influxdb
            restart: unless-stopped
            volumes:
                - ./volume/influxdbdata:/var/lib/influxdb2
                - ./volume/influxdbconfig:/etc/influxdb2
        ports:
            - "8086:8086"
        environment:
            DOCKER_INFLUXDB_INIT_MODE: setup
            DOCKER_INFLUXDB_INIT_USERNAME: user
            DOCKER_INFLUXDB_INIT_PASSWORD: password
            DOCKER_INFLUXDB_INIT_ORG: organization
            DOCKER_INFLUXDB_INIT_BUCKET: bucket
            DOCKER_INFLUXDB_INIT_ADMIN_TOKEN: testtoken
    ```
6. Run the command `docker compose up -d`.

> IMPORTANT
> - The flag `-d` in the command runs docker in detached mode (on the background).
> - With this command we download a mariadb docker image.
> - We configure a volume in docker called `influxdata` where we store the data on the system. Then we mapped it to the directory `/var/lib/influxdb2`, which is where influxdb writes and stores all persistent data.
> - We mapped the host's port 8086 to the influxdb's container port 8086.
> - We configure the user and its password.
> - We also created a bucket called `bucket`.

