> [Learning](https://mackcloud.mackenzie.br/gitlab/fci/learning/-/blob/main/README.md)>[Identity Provider](https://mackcloud.mackenzie.br/gitlab/fci/learning/-/blob/main/IdentityProvider/README.md)>Keycloak with Docker

# ![logo](../logo/keycloakLogo.png) Running Keycloak with Docker

## Requirements

1. [Docker](https://mackcloud.mackenzie.br/gitlab/fci/learning/-/blob/main/virtualization/docker-on-debian.md)
- Required to create and run the Keycloak container.
2. [PostgreSQL](https://mackcloud.mackenzie.br/gitlab/fci/learning/-/blob/main/database/postgresql.md).

## 1. Create the directories

```bash
mkdir ~/keycloak
cd keycloak
```

```bash
mkdir ~/keycloak
mkdir ~/postgres
```

## 2. Start Compose (Postgres and Keycloak)

Create the `docker-compose.yml` file with the following content:

>To choose the directory where to save, modify the line: `volume`

>For Macklepas environment (debian OS) use in `volume`: `/TEMP/user/...`


```bash
services:
  keycloak:
    container_name: keycloak_app
    image: quay.io/keycloak/keycloak:26.1.2
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 1G
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - /keycloak/keycloak/themes:/opt/keycloak/themes
    environment:
      KEYCLOAK_ADMIN: admin
      KEYCLOAK_ADMIN_PASSWORD: admin
      KC_HOSTNAME: localhost
      KC_HTTP_RELATIVE_PATH: /keycloak
      KC_DB_URL: jdbc:postgresql://keycloak_postgres:5432/keycloak
      KC_DB: postgres
      KC_DB_USERNAME: keycloakuser
      KC_DB_PASSWORD: keycloakpassword
      KC_HTTP_ENABLED: "true"
      KC_HOSTNAME_STRICT: "false"
    depends_on:
      - keycloak_postgres
    networks:
      - keycloak-network
    command: start-dev

  keycloak_postgres:
    container_name: keycloak_postgres
    image: postgres:15
    restart: unless-stopped
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: keycloak
      POSTGRES_USER: keycloakuser
      POSTGRES_PASSWORD: keycloakpassword
    volumes:
      - /keycloak/postgres/volume/postgres_data:/var/lib/postgresql/data
    networks:
      - keycloak-network

networks:
  keycloak-network:
    driver: bridge
    external: false
```

Run:

```bash
docker compose up -d
```

# 3. Check the Connection for Keycloak
To check if Keycloak is working, go to:

```bash
http://localhost:8080/keycloak
```

**User:** admin
**Password:** admin

---


