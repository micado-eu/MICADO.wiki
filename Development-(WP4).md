# MICADO Platform Development Overview

The MICADO platform aims to provide an integrated solution for migrants, public administrators, and NGOs, offering various services through modular and swappable components. The platform's development strategy emphasizes the use of open-source technologies, ease of adoption, and flexibility in integration. The development environment leverages containerization to streamline deployment and manage dependencies effectively.

## MICADO Architectural Components

1. **Frontend Applications**: These include various interfaces for different user groups (e.g., migrants, public administrators, NGOs). The frontend applications are designed to be modular and swappable, allowing for different frameworks or technologies to be used as needed. The chosen framework is open source, ensuring flexibility and ease of integration.

2. **Backend Services**: The backend services are implemented using open source technologies to handle the business logic and data processing. These services are designed to be interchangeable, supporting different implementations that adhere to the defined API specifications.

3. **Database**: The project uses an open source database to store and manage data. The database choice emphasizes the ability to swap out the database technology if needed, without affecting the overall architecture, due to the use of standardized data access layers.

4. **Authentication and Authorization**: An open source identity management system, Keycloak, is integrated to handle user authentication and authorization. This system is modular, allowing for replacement with other identity management solutions if required. Keycloak realms are used to create isolated management spaces for different user groups and applications.

5. **Translation Platform**: A translation platform is included to manage multilingual content. This platform is crucial for the diverse user base of the MICADO project, ensuring that all users can access content in their preferred language. The translation platform is open source and can be swapped out if needed to accommodate different translation workflows or tools.

### Keycloak Realms

Keycloak realms are isolated management spaces within a Keycloak instance, each managing a set of users, credentials, roles, and groups independently. This isolation allows for more secure and organized management of users and permissions. In the MICADO platform, three separate realms are created in Keycloak, one for each application (Migrant, PA, and NGO). 

#### Benefits of Using Keycloak Realms:

- **Isolation**: Each realm is isolated from the others, ensuring that users and roles specific to one application do not interfere with others.
- **Security**: Provides enhanced security by segregating user management and access control.
- **Flexibility**: Allows for independent customization and configuration for each application's authentication and authorization requirements.

### Backend Application

The backend application of the MICADO platform is built using the LoopBack framework in Node.js. LoopBack is a highly extensible, open-source Node.js framework that enables the creation of dynamic end-to-end REST APIs with minimal coding. It integrates seamlessly with databases, services, and other backend systems.

#### Key Features:
- **Integration with Weblate**: Weblate is an open-source translation platform used to manage multilingual content. The backend integrates with Weblate to provide translation services, ensuring that content is accessible in multiple languages.
- **Integration with Keycloak**: Keycloak is an open-source identity and access management solution. The backend application uses Keycloak for user authentication and authorization, ensuring secure access to the platform’s resources.

### Frontend Applications

The MICADO platform includes three main frontend applications: the NGO application, the migrant application, and the PA (Public Administration) application. All these applications are developed using the Vue.js framework and Quasar Framework, which is a high-performance, Material Design 2, and full front-end stack framework for Vue.js.

#### NGO Application:
The NGO application is designed for Non-Governmental Organizations to interact with the MICADO platform. It provides a user-friendly interface to manage services and communicate with other stakeholders.

#### PA Application:
The PA application is tailored for Public Administrators. It offers tools for managing administrative tasks, coordinating with NGOs and migrants, and accessing various services provided by the MICADO platform.

#### Migrant Application:
The migrant application is designed specifically for migrants to access services and information. It is developed as a Progressive Web Application (PWA), which combines the best features of web and mobile apps.

##### Progressive Web Application (PWA)

A Progressive Web Application (PWA) is a type of application software delivered through the web, built using common web technologies including HTML, CSS, and JavaScript. PWAs are intended to work on any platform that uses a standards-compliant browser, including both desktop and mobile devices.

###### Key Features of PWAs:
- **Offline Capability**: PWAs can work offline or in low-network conditions by caching content and resources.
- **Installable**: Users can install PWAs on their devices, making them accessible from the home screen without needing to go through an app store.
- **Responsive Design**: PWAs are responsive and work seamlessly on a variety of devices and screen sizes.
- **Push Notifications**: PWAs can send push notifications to engage users even when the application is not active.
- **Automatic Updates**: PWAs update automatically without needing user intervention, ensuring users always have the latest version.

## Development Approach Strategy

The MICADO development strategy is built upon several key principles:
1. **Swappability of Components**: Ensuring that components can be easily replaced or updated with minimal impact on the overall system.
2. **Reduced Coding**: Promoting the use of APIs for integration to minimize the need for custom coding.
3. **Ease of Use**: Making the system accessible for both developers and end users through user-friendly interfaces and modular design.
4. **Open Source Adoption**: Utilizing open-source technologies to avoid licensing issues, ensure code transparency, and prevent vendor lock-in.

In the repository [micado-development](https://github.com/micado-eu/micado-development), the development process is structured to facilitate the creation of a comprehensive, modular, and scalable platform. The repository contains the necessary scripts and configurations to set up the development environment, including the backend, frontend applications, and supporting services.
Refer to that repository for detailed and up-to-date instructions on setting up the development environment.

## Repository Structure and Development Setup

The MICADO development repository has been created to provide a holostic approach to the development of the platform and is structured to facilitate easy setup and development. After executing the development setup scripts, the final directory layout will look like this:

```
micado_development/
├── backend/
├── db_data/
├── git_data/
├── migrant_application/
├── ngo_application/
├── pa_application/
├── portainer-data/
├── redis_data/
├── shared_images/
├── traefik-acme/
├── translations_dir/
├── weblate_data/
├── clone_micado_development.sh
├── setup_micado_repos.sh
├── create_micado_ca_and_micado_local_cert.sh
├── .env
└── docker-compose.yaml
```

- **clone_micado_development.sh**: Script to clone the micado_development repository, set up the environment, and configure the local machine.
- **setup_micado_repos.sh**: Script to clone additional repositories and create required directories.
- **create_micado_ca_and_micado_local_cert.sh**: Script to create and install SSL certificates for the `micado.local` domain.
- **.env**: Environment variables file for Docker Compose.
- **docker-compose.yaml**: Docker Compose configuration file.

#### Cloned Applications and Independent Development

The development scripts will clone the main applications required for the MICADO platform, creating a structured environment where each application can be developed independently. The main applications cloned into this structure include:

- **backend/**: Contains the backend code repository.
- **migrant_application/**: Contains the migrant application code repository.
- **pa_application/**: Contains the PA (Public Administration) application code repository.
- **ngo_application/**: Contains the NGO (Non-Governmental Organization) application code repository.

This setup allows developers to focus on individual components of the MICADO platform while having a fully operational environment. Each application repository can be developed and tested independently, but when combined, they form the complete MICADO system. The Docker Compose configuration ensures that all services are properly orchestrated, enabling the entire platform to be executed seamlessly.

### Development Configuration for Frontend Services

In the `docker-compose.yaml` file, the frontend services are configured to start in a development mode. This enables features like hot reloading, which automatically updates the application in the browser whenever files are changed. Here is an example command used for the `data_migrants` service:

```yaml
data_migrants:
  image: node:latest
  command: bash -c "cd /app && npm install && npm run dev"
  volumes:
    - ./migrant_application:/app
  environment:
    - NODE_ENV=development
  ports:
    - "8081:8080"
```

This setup mounts the local `migrant_application` directory to `/app` inside the container, runs `npm install` to install dependencies, and then starts the development server with `npm run dev`. The `volumes` directive ensures that changes made to the local files are reflected inside the container, enabling hot reloading.

### IDE Configuration and Development Workflow

For optimal productivity, it is recommended to open each application folder in a separate instance of your Integrated Development Environment (IDE). This approach has several advantages:

- **Isolation**: Each project is isolated in its own workspace, reducing the risk of accidentally modifying the wrong project.
- **Focused Development**: Developers can focus on a single application at a time, with all relevant tools and configurations at their disposal.
- **Resource Management**: IDEs can be resource-intensive, and opening multiple instances allows better management of system resources.

To do this:
1. **Open the Backend Application**:
    - Open your IDE (e.g., Visual Studio Code, WebStorm).
    - Navigate to the `backend` directory and open it.

2. **Open the Migrant Application**:
    - Open a new instance of your IDE.
    - Navigate to the `migrant_application` directory and open it.

3. **Open the PA Application**:
    - Open another instance of your IDE.
    - Navigate to the `pa_application` directory and open it.

4. **Open the NGO Application**:
    - Open another instance of your IDE.
    - Navigate to the `ngo_application` directory and open it

.

### Environment Preparation and Development Steps

To prepare your development environment, follow these steps:

1. **Download and Execute the Development Environment Creation Script**:
    ```bash
    wget --no-cache https://raw.githubusercontent.com/micado-eu/micado_development/main/clone_micado_development.sh
    chmod +x clone_micado_development.sh
    ./clone_micado_development.sh
    ```

    This script will:
    - Clone the `micado_development` repository.
    - Change into the `micado_development` directory.
    - Make the `setup_micado_repos.sh` script executable.
    - Execute the `setup_micado_repos.sh` script to set up additional repositories and directories.
    - Generate and install SSL certificates using `create_micado_ca_and_micado_local_cert.sh`.
    - Edit the `/etc/hosts` file to map the `micado.local` domain to localhost.

2. **Setup Script Execution**:
    The `setup_micado_repos.sh` script will:
    - Clone the backend, migrant_application, pa_application, and ngo_application repositories.
    - Create necessary directories for development.

3. **Generate and Install SSL Certificates**:
    The `create_micado_ca_and_micado_local_cert.sh` script will:
    - Create a certificate authority (CA).
    - Issue certificates for the `micado.local` domain.
    - Install these certificates to ensure secure communication within the development environment.

    **Adding the Generated CA to Browser Trusted Certificates**:
    To ensure that the SSL certificates generated by the `create_micado_ca_and_micado_local_cert.sh` script are trusted by your browser, you need to add the generated Certificate Authority (CA) to your browser's trusted certificates. Here is how you can do it in Firefox:

    1. **Locate the CA Certificate**:
        The `create_micado_ca_and_micado_local_cert.sh` script generates a CA certificate file named `ca.crt`. Ensure you have this file available.

    2. **Open Firefox Preferences**:
        - Click on the menu button (three horizontal lines) in the top right corner of Firefox.
        - Select "Settings" or "Preferences" (depending on your Firefox version).

    3. **Access Certificates Settings**:
        - In the "Settings" or "Preferences" window, go to the "Privacy & Security" panel.
        - Scroll down to the "Certificates" section.
        - Click on the "View Certificates" button.

    4. **Import the CA Certificate**:
        - In the "Certificate Manager" window that opens, go to the "Authorities" tab.
        - Click on the "Import..." button.
        - Navigate to and select the `ca.crt` file.
        - When prompted, ensure that at least the option "Trust this CA to identify websites" is checked.
        - Click "OK" to complete the import.

    5. **Restart Firefox**:
        - Close and reopen Firefox to apply the changes.

4. **Configure the Environment Variables**:
    Edit the `.env` file to set the appropriate values for your environment. Example:
    ```
    POSTGRES_USER=micado_user
    POSTGRES_PASSWORD=micado_pass
    POSTGRES_DB=micado_db
    KEYCLOAK_USER=admin
    KEYCLOAK_PASSWORD=admin
    PGROONGA_IMAGE_TAG=latest
    ...
    ```

5. **Run Docker Compose**:
    Use Docker Compose to set up the environment:
    ```bash
    docker-compose up -d
    ```

    This will start all the necessary services defined in the `docker-compose.yaml` file.

### MICADO.local Domain Strategy

The MICADO platform uses the `micado.local` domain to ensure that all services are reachable within the development environment. This setup is automated by the `clone_micado_development.sh` script, which:
- Edits the `/etc/hosts` file to add entries mapping the `micado.local` subdomains to localhost.
- Uses the `create_micado_ca_and_micado_local_cert.sh` script to generate and install SSL certificates for secure communication.

### Accessing Services

The MICADO platform services are exposed via Traefik, making them accessible through the `micado.local` domain without needing to specify ports:

- **API**: http://api.micado.local
- **Keycloak (Identity Management)**: http://identity.micado.local
- **Migrant Application**: http://migrants.micado.local
- **PA Application**: http://pa.micado.local
- **NGO Application**: http://ngo.micado.local
- **Traefik Dashboard**: http://traefik.micado.local
- **Weblate (Translation Platform)**: http://translation.micado.local
- **Git Server**: http://git.micado.local

### Connecting to the Database

To connect to the MICADO database:
- **Host**: `localhost`
- **Port**: `5432`
- **User**: `micado_user` (as defined in the `.env` file)
- **Password**: `micado_pass` (as defined in the `.env` file)
- **Database**: `micado_db` (as defined in the `.env` file)


### Custom Docker Images for Development

The MICADO project has created custom Docker images to facilitate development. These images include pre-installed dependencies and tools needed for developing the frontend and backend applications. Here is an example of a custom Docker image for developing Quasar-based Vue.js applications:

```Dockerfile
FROM node:14.21.3

ENV NODE_ENV=dev

RUN true \
    && npm install -g @quasar/cli@1.1.2 \
    && install -d -m 0755 -o node -g node /code \
    && true

RUN apt-get update && \
    apt-get install -y gettext-base && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /code

EXPOSE 8080 8000 80

USER node
```

#### Features of the Quasar Development Image:
- **Global Quasar CLI**: The image includes the Quasar CLI installed globally, allowing for easy creation, development, and management of Quasar projects.  The version is the one compatible with the latest upgradable version for release V2 of Vue.js
- **Pre-installed Dependencies**: Essential tools and dependencies, such as gettext-base, are pre-installed, reducing the setup time for developers.  This is needed to allow the development preparationo script to substitute the values of the keycloak client secrets needed for the development environment.
- **User Configuration**: The working directory is set to `/code`, and the container runs as the `node` user, providing a secure and consistent environment.
- **Port Exposure**: Multiple ports (8080, 8000, and 80) are exposed to facilitate development and testing of applications.


### CI/CD Pipeline
All images of the MICADO platform are built using a CI/CD pipeline. This pipeline is triggered by a GitHub action and is responsible for building the Docker images and pushing them to the GitHub Container Registry.

This GitHub Actions workflow is designed to streamline the process of building and publishing Docker images automatically, ensuring that any changes in the codebase are quickly integrated into a continuous delivery pipeline. Its primary purpose is to simplify the deployment of Docker images by automating the build, tag, and push operations to a container registry—in this case, GitHub Container Registry (ghcr.io). By triggering on specific branches or tags, this workflow fits into a typical DevOps pipeline, where automation reduces manual effort and increases the reliability of the deployment process.

**General Overview**

- **Triggering on Code Changes**: The workflow is set to run every time a change is pushed to key branches (master or 2024) or when a new version tag (e.g., v1.0, v2.1) is created. This setup is intentional, ensuring that production-level or version-specific changes automatically trigger the build and deployment process. This fits well into a development strategy where each significant push should lead to a new Docker image being created and potentially deployed.

- **Environment Configuration**: Two environment variables are defined to ensure flexibility and maintainability. REGISTRY points to GitHub Container Registry, which is the destination where the Docker image will be published. IMAGE_NAME dynamically references the GitHub repository name, ensuring that the Docker image is named after the repository itself. This makes the workflow adaptable across different projects without the need to hardcode specific image names or registries.

- **Building and Pushing the Docker Image**: The core of the workflow is a single job that runs on an Ubuntu machine (ubuntu-latest). After checking out the repository’s code, the job logs in to the container registry, retrieves relevant metadata (tags and labels), builds the Docker image, and pushes it to the registry.

- **Extracting Metadata**: One key aspect of this workflow is the extraction of metadata such as tags and labels from the Git repository. This step is important because it allows the workflow to create meaningful, versioned Docker images. The image tags may reflect the branch, commit hash, or specific version tags like v1.0. Proper tagging is crucial in environments where different versions of an image are deployed across different stages, such as development, staging, and production.

- **Automated Push to Container Registry**: Once the image is built, it is automatically pushed to the GitHub Container Registry. This is a critical aspect of DevOps and CI/CD practices, as it ensures that new images are always available for deployment without manual intervention. Automating this step helps reduce errors and speeds up the release process.

_Why This Workflow is Useful_:

- **Consistency and Reliability**: By automating the process of building and pushing Docker images, the workflow ensures consistency. Each time a change is made in the relevant branches, a new image is built, eliminating discrepancies between the code and the deployed containers. This makes the workflow highly reliable for deployment in production environments where consistency is key.

- **Time-Saving**: Automation removes the need for developers to manually build, tag, and push Docker images. Instead, the workflow handles everything after a code push, saving time and allowing developers to focus on coding rather than infrastructure management.

- **CI/CD Integration**: The workflow fits into a continuous integration and continuous delivery (CI/CD) pipeline, making it easier to roll out new features or bug fixes. As soon as code is merged into key branches or a new version is tagged, a new Docker image is built and pushed to the registry, ready for deployment. This is essential for modern development teams that prioritize rapid iterations and frequent deployments.

- **Version Control Through Tags**: Tagging Docker images based on Git tags ensures that each version of the application has a corresponding Docker image. This is beneficial when you need to deploy specific versions in different environments or roll back to previous versions if an issue arises.

### Summary

The MICADO platform's development approach focuses on modularity, ease of integration, and the use of open-source components. By leveraging Docker and a well-defined environment setup process, developers can quickly get started with development and ensure all services are reachable within the `micado.local` domain. This setup promotes efficient development workflows and ensures a seamless integration experience across various components of the platform.