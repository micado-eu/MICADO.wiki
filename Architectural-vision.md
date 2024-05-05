The approach the the project will use in designing the architecture of the _universal platform_ is to follow a modular service oriented approach composed of the components described in the following sections.

By leveraging pre-existing open-source components, the project sought to streamline the overall architecture. Integration was achieved through accessible APIs, presenting users with a cohesive experience while abstracting away the intricacies of the underlying infrastructure. This approach aimed to enhance maintainability and fortify the solution's robustness.

The deployment strategy will involve employing a containerized solution, enabling scalability and facilitating straightforward deployment processes.

### Components
The diagram shows the different platform components that will be deployed in the _universal platform_.
![alt text](img/docker-compose.png)

#### micado_db
This component hosts a PostgreSQL database. PostgreSQL is a powerful, open-source relational database management system.
The image used (groonga/pgroonga) this includes additional features or optimizations specific to Groonga and PGroonga, which are extensions for full-text search in PostgreSQL, to answer to the needs of a valid multilanguage search in the application.
Volumes are mounted to persist data (/var/lib/postgresql/data) and initialize the database (/docker-entrypoint-initdb.d).

#### keycloak
Keycloak is an open-source identity and access management solution.
This component imports a realm configuration (realm.json) and themes for customizing the login pages.
It depends on micado_db for storing identity-related data and traefik for routing traffic.
Keycloak is crucial for handling user authentication, authorization, and user management within the application.

#### traefik
Traefik is a modern reverse proxy and load balancer.
It dynamically configures routes based on Docker services.
It exposes ports 80 and 443 for HTTP and HTTPS traffic respectively.
Traefik automatically manages SSL certificates using Let's Encrypt for securing connections.
It provides an API dashboard for monitoring and managing traffic.
Traefik is the central entry point for incoming web traffic, managing routing to various backend services.

#### nginx
NGINX is a high-performance web server and reverse proxy.
This component serves static content for different parts of the application (e.g., migrants, pa, ngo) using mounted volumes.
NGINX acts as a frontend for serving web content and possibly for load balancing or proxying requests to backend services.
It depends on traefik for routing incoming traffic.


#### data_migrants, data_pa, data_ngo
These services host separate Vue.JS applications for serving the 3 MICADO applications.
Each application serves different content or functionality tailored to migrants, pa (public administration), or ngo (non-governmental organization) users.
The mounted volumes provide a way to share data between the Docker container and the host filesystem.

#### backend
This service hosts the backend logic of the application.
It includes APIs, business logic, and communication with the database.
The backend provides RESTful endpoints for frontend applications to consume.
It depends on the micado_db service for database connectivity.

#### translation platform
The following components constitute the translation platform.  It offers the MICADO _universal platform_ an on premise translation solution.

##### git
Gitea is a self-hosted Git service.
This service provides Git repository hosting capabilities, similar to GitHub or GitLab.
Traefik is configured to route traffic to this service, making it accessible via HTTP and HTTPS.
It's a crucial component for version control for the translation platform.

##### weblate
Weblate is a web-based translation platform.
It allows teams to collaboratively translate software and documentation.
This service depends on the micado_db for storing translation data and the cache service for caching.
Weblate enhances the application's accessibility by enabling multilingual support.

##### cache
Redis is used as a caching layer.
It improves the performance of the application by storing frequently accessed data in memory.
Redis can be used for various caching purposes, such as session management, caching database queries, or storing transient data.

#### administration
The components below constitute the administration tools available to administrators of the _universal platform_.
##### portainer
Portainer is a container management tool.
It provides a user-friendly interface for managing Docker containers, images, volumes, and networks.
This service helps administrators monitor and control the Docker environment, making it easier to deploy, manage, and scale containers.



