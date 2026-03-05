> [Learning](../README.md)>[Databases](./README.md)>MariaDB

# ![logo](../logo/mariadbLogo.png) MariaDB
## Introduction
This tutorial explains how to configure and execute mariaDB, a relational **DataBase Management System**(DBMS) compatible with MySQL.

## Pre-requisites
- Debian environment installed and configured.
    - [Running Debian in a Windows Host.](../virtualization/WindowsSubsystemForLinux.md?ref_type=heads)
- [Docker installed and configured.](../virtualization/docker-on-debian.md?ref_type=heads)

## Configuring MariaDB to run with Docker

1. Login into your Debian user.
2. Go to your home directory.
    `cd`. If are you in ambient Mackleaps/debian  create in the folder `~/TEMP/`
3. Create a mariaDB directory.
    `mkdir mariadb`
4. Access the directory.
    `cd mariadb`
5. Create a file named `docker-compose.yml` and add the following content:
    `touch docker-compose.yml`
    ```yml
    services:
        db:
            image: mariadb
            container_name: mariadb
            environment:
                MARIADB_ROOT_PASSWORD: passwd
                MARIADB_USER: mariadbuser
                MARIADB_PASSWORD: userpasswd
                MARIADB_DATABASE: db_test
            ports:
                - "3306:3306"
            restart: always
            volumes: 
                - ./volume/mariadb:/var/lib/mysql
    ```
    > Note
    > For the MackLEAPS environment the file is slightly changed:
    ```yml
    services:
        db:
            image: mariadb
            container_name: mariadb
            environment:
                MARIADB_ROOT_PASSWORD: passwd
                MARIADB_USER: mariadbuser
                MARIADB_PASSWORD: userpasswd
                MARIADB_DATABASE: db_test
            ports:
                - "3306:3306"
            restart: always
            volumes:
            - /TEMP/<user>/volume/mariadb:/var/lib/mysql
    ```
6. Run the command `docker compose up -d`.

> IMPORTANT
> - The flag `-d` in the command runs docker in detached mode (on the background).
> - With this command we download a mariadb docker image.
> - We configure a volume in docker called `mariadb_data` where we store the data on the system. Then we mapped it to the directory `/var/lib/mysql`, which is where mariadb writes and stores all persistent data.
> - We mapped the host's port 3306 to the mariadb's container port 3306 ( where we do the connection with the *DBMS*).
> - We configure the root password for the *DMBS*.
> - We configure the user and its password for the *DMBS*.
> - We also created a database on the *DMBS* called `db_test`.
> - The directive `restart: always`, tell docker that the *DBMS* container with mariadb should be initialized together with the host system.


## Testing the *DBMS* connection
### Using the command line client 
1. Install the mariadb's command line client on the docker's host. If your are using a MackLeaps workstation you do not need to install the mariadb-client, it is already installed!
    `sudo apt install mariadb-client`
2. Check the IP address from the docker's host
    `ip addr | grep eth0`
3. Take note of the address

    > If nothing shows up, use the localhost IP or 0.0.0.0

4. Connect to the *DBMS* with the root user, you will need to provide the password to connect to the DBMS.
    `mariadb -h <IP from host machine> -u root -p`
5. Run the command
    `show databases;`

> Among the standard mariadb/mysql databases, we should have the db_test database

![alt text](images/mariaDBImage1.png)

### Connecting to the DBMS using the java application DBeaver

If you do not have DBeaver installed in your development box, follow the instructions to [install DBeaver](./DBeaverInstall.md).

Connect to your database:

1. On the main screen, click on database and new connection. On this screen, select mariadb and continue.

![alt text](images/mariaDBImage2.png)

2. On the configuration screen change the localhost for the IP address that you got from before.
3. As we already configured the default port for mariaDB we don't need to change the configuration for default port. 
4. In this test, using the root user, without informing a database, we will just test the connection with the *DBMS*
> Keep in mind that we configured the root passowrd as `passwd` on the docker-compose.yml file.
> We also configured another user called mariadbuser with the password `userpasswd` and a database called db_test.

```yml
      MARIADB_ROOT_PASSWORD: passwd 
      MARIADB_USER: mariadbuser 
      MARIADB_PASSWORD: userpasswd 
      MARIADB_DATABASE: db_test 
```

![alt text](images/mariaDBImage3.png)

5. Click in 'Test connection'
6. After concluding the test, click on Done.

## Comments
In the docker-compose file we configured so that the container would always restart with the host.

You should create your own database for your project within the *DBMS* (we can have multiple databases configured on the same *DMBS*)
