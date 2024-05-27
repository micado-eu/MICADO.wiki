### MICADO Project GitHub Repositories Overview

The MICADO project, funded by the EU, involves several GitHub repositories to manage its various components and facilitate development. Here’s an overview of the key repositories and their purposes:

1. **MICADO** (main repository):
   - **Purpose**: This repository serves as the primary repository for the MICADO project, containing overall project documentation, dissemination materials, and coding for the project. It includes the public project's documentation and a feature plan based on user stories collected during co-creation workshops.
   - **Usage**: It acts as a central hub for information and coordination across the project's various components and activities.

2. **Backend**:
   - **Purpose**: The backend repository contains the core business logic and API implementation for the MICADO platform. It includes the database schema and configurations necessary for development and production.
   - **Usage**: Developers use this repository to manage backend services, including API endpoints and database migrations. The Docker Compose setup facilitates local development and testing environments.

3. **migrant_application**:
   - **Purpose**: This repository hosts the frontend application designed for migrants. It provides an interface to help migrants access various services and information.
   - **Usage**: Built using Vue.js, this application includes components that cater specifically to the needs of migrants, facilitating their integration process.

4. **ngo_application**:
   - **Purpose**: This repository contains the frontend application for Non-Governmental Organizations (NGOs). It helps NGOs manage and provide services to migrants.
   - **Usage**: Similar to the migrant application, it is developed using Vue.js and provides tailored tools and interfaces for NGO workers.

5. **pa_application**:
   - **Purpose**: The Public Administration (PA) application is designed to assist government entities in managing migrant services and data.
   - **Usage**: This application, developed in JavaScript, provides administrative tools and dashboards to streamline public service delivery to migrants.

6. **micado_deployment**:
   - **Purpose**: This repository contains the deployment scripts and configurations for the MICADO platform. It includes Docker Compose files and other setup scripts necessary for deploying the entire MICADO ecosystem.
   - **Usage**: It provides a comprehensive deployment strategy using container technology, making it easier to manage and deploy the MICADO components in a controlled manner.

7. **quasar**:
   - **Purpose**: The quasar repository contains the Dockerfile for the development image of the frontend applications.
   - **Usage**: This repository is essential for setting up the development environment for the frontend applications of the MICADO platform. It ensures that developers have a consistent environment that matches the production setup, simplifying the development and testing process.

8. **installer**:
   - **Purpose**: The installer repository includes scripts and tools for setting up the MICADO platform. It automates the installation process, ensuring that all necessary components and dependencies are correctly installed and configured.
   - **Usage**: This repository is used to streamline the deployment process, making it easier for new users and developers to set up the MICADO environment. It supports both development and production installations, providing a reliable and repeatable setup process.

Each of these repositories is designed to address specific aspects of the MICADO project, ensuring modularity, ease of deployment, and maintenance. The project emphasizes the use of open-source components, swappability, and ease of integration to maximize adoption and sustainability. You can explore these repositories further on the [MICADO GitHub page](https://github.com/micado-eu).