> [Learning](../README.md)>[Databases](./README.md)>PostgreSQL

# ![logo](../logo/postgresLogo.png)  PostgreSQL Setup with Docker

This tutorial teaches you how to run a **PostgreSQL container** and perform basic operations.


## Requirements

- Debian operating system installed.
  - [Windows Host - WSL installation](../virtualization/docker-on-debian.md?ref_type=heads)

- [Docker installed and configured.](../virtualization/docker-on-debian.md?ref_type=heads)

---

## 1. Create Project Directory

If are you in ambient Mackleaps/debian  create in the folder `~/TEMP/`

```bash
mkdir ~/postgres
cd ~/postgres
```

---

## 2. Create `docker-compose.yml`

Create a `docker-compose.yml` file with the following content:

```yaml
services:
  postgres:
    container_name: postgres_container
    image: postgres:15
    restart: unless-stopped
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: test
      POSTGRES_USER: testuser
      POSTGRES_PASSWORD: testpassword
    volumes:
      - ./volume/postgres_data:/var/lib/postgresql/data

```

---

## 3. Start the PostgreSQL Container

```bash
docker compose up -d
```

Check the running container:

```bash
docker ps
```

You should see `postgres_container` running.

---

## 4. Enter the Container

```bash
docker exec -it postgres_container bash
```

Once inside, open the PostgreSQL CLI:

```bash
psql -U testuser -d test
```

---

## 5. Create a Table

Inside the PostgreSQL CLI, run:

```sql
CREATE TABLE employees (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50),
    role VARCHAR(50),
    salary NUMERIC
);
```

---

## 6. Insert Data into the Table

```sql
INSERT INTO employees (name, role, salary) VALUES
('Alice', 'Developer', 5000),
('Bob', 'Manager', 7000),
('Charlie', 'Analyst', 4000);
```

---

## 7. Query the Table

```sql
SELECT * FROM employees;
```

You should see the rows you just inserted.

---

## 8. Exit PostgreSQL and Container

```sql
\q
exit
```

---
