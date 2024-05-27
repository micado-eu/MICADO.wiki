### Using Docker Compose in the MICADO Project

To develop the MICADO platform, Docker Compose is used to achieve a uniform development environment across different teams. Docker Compose simplifies the setup and management of multi-container Docker applications, ensuring consistency and reducing setup time for developers. This guide provides detailed steps for troubleshooting Docker Compose issues using the provided `docker-compose.yaml` file.

### Prerequisites

#### 1. **Create a `.env` File**

The `.env` file is necessary for setting environment variables used in the `docker-compose.yaml` file. Create a `.env` file in the root of your project with the following content as a sample:

```env
PGROONGA_IMAGE_TAG=latest
POSTGRES_DB=micado
POSTGRES_USER=micado
POSTGRES_PASSWORD=micado_password

KEYCLOAK_IMAGE_TAG=latest
KEYCLOAK_DB_USER=keycloak_user
KEYCLOAK_DB_SCHEMA=public
KC_LOG_LEVEL=info
KC_REALM_NAME=micado_realm
KEYCLOAK_ADMIN=admin
KEYCLOAK_ADMIN_PASSWORD=admin_password
IDENTITY_HOSTNAME=identity.local

GF_HOSTNAME=grafana.local
GF_SERVER_HTTP_PORT=3000
GF_ADMIN_USERNAME=admin
GF_ADMIN_PASSWORD=admin_password

MICADO_GIT_URL=https://git.example.com
ROCKETCHAT_HOSTNAME=chat.local
ROCKETCHAT_ADMIN=admin
ROCKETCHAT_ADMIN_PWD=admin_password
MICADO_DB_PWD=micado_db_password
MICADO_DB_USER=micado_user
MICADO_DB_SCHEMA=public

ANALYTIC_HOSTNAME=analytics.local
COUNTLY_MIGRANTS_APP_ID=app_id
COUNTLY_MIGRANTS_API_KEY=api_key
COUNTLY_ADMIN=admin
COUNTLY_ADMIN_PWD=admin_password

MIGRANTS_HOSTNAME=migrants.local
PA_HOSTNAME=pa.local
NGO_HOSTNAME=ngo.local
```

#### 2. **Create the Docker Network**

Create the Docker network that will be used by the services in the `docker-compose.yaml` file:

```sh
docker network create micado_net_dev
```

### Docker Compose Usage and Troubleshooting

### 1. **Check Container Status**

Start by verifying the status of your containers using Docker Compose:

```sh
docker-compose ps
```

This command will show the status of all services defined in your Compose file. Look for any services that have exited or are continuously restarting.

### 2. **Inspect Logs**

Review the logs for each service to identify any errors or issues:

```sh
docker-compose logs <service_name>
```

Use the `-f` flag to follow the logs in real-time:

```sh
docker-compose logs -f <service_name>
```

### 3. **Inspect Service Details**

Inspect the details of a specific service to understand its configuration and current state:

```sh
docker-compose exec <service_name> env
```

You can also inspect the container details directly if needed:

```sh
docker inspect <container_id>
```

### 4. **Check Health Status**

If you have configured health checks for your services, you can verify their health status:

```sh
docker-compose ps
```

The `STATE` column will show `healthy`, `unhealthy`, or `starting`.

### 5. **Access Service Shell**

Access the shell of a running service to investigate further:

```sh
docker-compose exec <service_name> /bin/bash
```

or for Alpine-based services:

```sh
docker-compose exec <service_name> /bin/sh
```

### 6. **Check Environment Variables**

Ensure that all required environment variables are correctly set. Missing or incorrect environment variables can cause services to fail:

```sh
docker-compose exec <service_name> printenv
```

### 7. **Validate Docker Compose Configuration**

Validate your Compose file to check for syntax errors and view the effective configuration:

```sh
docker-compose config
```

### 8. **Check Network Configuration**

Ensure that the services are connected to the correct network and can communicate with each other:

```sh
docker network ls
docker network inspect micado_net_dev
```

### 9. **Review Resource Limits**

Check if your services have sufficient resources and are not hitting any limits:

```sh
docker-compose top
```

### 10. **Update Images**

Ensure that you are using the latest versions of the images. Outdated images may have bugs that have been fixed in newer versions:

```sh
docker-compose pull
```

### 11. **Recreate Services**

If there have been changes to the configuration or persistent issues, try recreating the services:

```sh
docker-compose down
docker-compose up -d --build
```

### Example Troubleshooting Scenario: Keycloak Service Not Starting

Let's troubleshoot a scenario where the Keycloak service is not starting as expected.

#### 1. **Check Service Status**

```sh
docker-compose ps
```

#### 2. **Inspect Keycloak Logs**

```sh
docker-compose logs keycloak
```

#### 3. **Inspect Keycloak Service**

Inspect environment variables and configurations:

```sh
docker-compose exec keycloak env
```

If more detailed inspection is needed:

```sh
docker inspect $(docker-compose ps -q keycloak)
```

#### 4. **Check Environment Variables**

Verify that environment variables in the `.env` file are correctly set:

```sh
cat .env
```

#### 5. **Access Keycloak Shell**

Access the Keycloak container shell for deeper inspection:

```sh
docker-compose exec keycloak /bin/bash
```

#### 6. **Check Health Status**

If the Keycloak service has a health check, verify its status:

```sh
docker inspect --format='{{json .State.Health}}' $(docker-compose ps -q keycloak)
```

### Conclusion

By following these steps, you can systematically identify and resolve issues with services managed by Docker Compose. Start with basic checks like service status and logs, then move on to more detailed inspections and configurations. If you encounter specific errors, providing log outputs and configuration details can help in diagnosing the problem more effectively.

### Additional Information

#### Sample Docker Compose File

Here’s the provided `docker-compose.yaml` file for reference:

```yaml
version: "3.9"
x-generic: &generic
  networks:
    - micado_net_dev
  logging:
    options:
      max-size: "12m"
      max-file: "5"
    driver: json-file

services:
  # DATABASE STUFF
  micado_db:    # MICADO DB
    image: groonga/pgroonga:${PGROONGA_IMAGE_TAG}
    env_file:
      - .env
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - type: volume
        source: postgres_data
        target: /var/lib/postgresql/data
      - type: volume
        source: postgres_init
        target: /docker-entrypoint-initdb.d
    labels:
      com.centurylinklabs.watchtower.enable: "false"
      docker_compose_diagram.cluster: "Database"
      docker_compose_diagram.icon: "diagrams.onprem.database.Postgresql"
    healthcheck:
      test: [ "CMD-SHELL", "pg_isready -d $${POSTGRES_DB} -U $${POSTGRES_USER}" ]
      interval: 10s
      timeout: 5s
      retries: 5
    <<: *generic

  # Identity management
  keycloak:     # IDENTITY SERVER
    image: quay.io/keycloak/keycloak:${KEYCLOAK_IMAGE_TAG}
    command: ["start-dev", "--import-realm"]
    environment:
      KC_DB: postgres
      KC_DB_USERNAME: ${KEYCLOAK_DB_USER}
      KC_DB_PASSWORD: ${POSTGRES_PASSWORD}
      KC_DB_URL: "jdbc:postgresql://micado_db:5432/${POSTGRES_DB}"
      KC_DB_SCHEMA: ${KEYCLOAK_DB_SCHEMA}
      KC_METRICS_ENABLED: true
      KC_LOG_LEVEL: ${KC_LOG_LEVEL}
      KC_REALM_NAME: ${KC_REALM_NAME}
      KEYCLOAK_ADMIN: ${KEYCLOAK_ADMIN}
      KEYCLOAK_ADMIN_PASSWORD: ${KEYCLOAK_ADMIN_PASSWORD}
      GF_URL: ${GF_HOSTNAME}:${GF_SERVER_HTTP_PORT}
      GF_ADMIN_USERNAME: ${GF_ADMIN_USERNAME}
      GF_ADMIN_PASSWORD: ${GF_ADMIN_PASSWORD}
      KEYCLOAK_ENABLE_HEALTH_ENDPOINTS: 'true'
      KEYCLOAK_ENABLE_STATISTICS: 'true'
      KC_HOSTNAME: ${IDENTITY_HOSTNAME}
      KC_PROXY: edge
      KC_PROXY_ADDRESS_FORWARDING: 'true'
      KC_HTTP_ENABLED: 'true'
      MIGRANTS_HOSTNAME: ${MIGRANTS_HOSTNAME}
      PA_HOSTNAME: ${PA_HOSTNAME}
      NGO_HOSTNAME: ${NGO_HOSTNAME}
    healthcheck:
      test: timeout 10s bash -c ':> /dev/tcp/127.0.0.1/8080' || exit 1
      interval: 10s
      timeout: 5s
      retries: 3
      start_period: 90s
    labels:
      traefik.enable: "true"
      traefik.http.routers.keycloak.rule: "Host(`${IDENTITY_HOSTNAME}`)"
      traefik.http.routers.keycloak.service: keycloak
      traefik.http.routers.keycloak.entrypoints: web,
```
