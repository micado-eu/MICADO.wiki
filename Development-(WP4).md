# State of the Art

The main goal at the beginning of WP4 was to define a methodology for assessing which software technologies could best benefit the project aims.

This methodology needed to be objective, scoped with the constraints of the project, and able to consider the specific technological background and capabilities of the partners.

A detailed checklist based on ISO standards was produced and used in the evaluation.

Some key pillars of the evaluation included the decision to consider open source software components that could provide numerous benefits: easier adoption by public administration due to the absence of licensing fees, the possibility to inspect the code, and avoidance of vendor lock-in.

# Architectural Design Principles

The design of the project's architecture was founded on these main cornerstones: 
- **Swappability of Components**: Most components needed to be swappable so that adopters could use their own software instead of the ones provided in MICADO. This feature aimed to ease adoption.
- **Reduced Coding**: Integration between software components had to be done through published APIs with minimal coding from the project. This feature supported sustainability.
- **Ease of Use**: Components adopted had to be easy to use for both developers and end users (where interfaces had to be exposed to end users).

# Development

The development phase started in sync with the co-creation activity. The initial aim was to produce a minimum viable product (MVP) to help consortium members gain a clear and visible understanding of what could be achieved and how.

It was equally important to have something tangible to show to stakeholders to help them better understand what MICADO was proposing.

To achieve this, the following architectural components were chosen and implemented, emphasizing **swappability** and the adoption of **open source components**:

### MICADO Architectural Components

1. **Frontend Applications**: These include various interfaces for different user groups (e.g., migrants, public administrators, NGOs). The frontend applications are designed to be modular and swappable, allowing for different frameworks or technologies to be used as needed. The chosen framework is open source, ensuring flexibility and ease of integration.

2. **Backend Services**: The backend services are implemented using open source technologies to handle the business logic and data processing. These services are designed to be interchangeable, supporting different implementations that adhere to the defined API specifications.

3. **Database**: The project uses an open source database to store and manage data. The database choice emphasizes the ability to swap out the database technology if needed, without affecting the overall architecture, due to the use of standardized data access layers.

4. **Authentication and Authorization**: An open source identity management system is integrated to handle user authentication and authorization. This system is modular, allowing for replacement with other identity management solutions if required.

5. **Translation Platform**: A translation platform is included to manage multilingual content. This platform is crucial for the diverse user base of the MICADO project, ensuring that all users can access content in their preferred language. The translation platform is open source and can be swapped out if needed to accommodate different translation workflows or tools.

### Implementation and Deployment

The MICADO development environment was operated on machines managed by CSI Piemonte. For security reasons, only internal users within the company had access to these machines. This posed the challenge of managing integration of development.

To address this, the development flow leveraged GIT and Docker, adopting strategies to ease the integration deployment.

#### General Deployment

The deployment strategy for MICADO utilized container technology, which allowed the project to identify and ship various components in an organized and controlled manner.

Deployment for MICADO was achieved using a Docker Compose solution. This approach was chosen for its operational simplicity, as setting up a Kubernetes cluster was deemed too complex and costly for development efforts. However, the container topology remains convertible to a Kubernetes deployment for potential production environments.

The deployment artifacts were managed in the [MICADO deployment repository](https://github.com/micado-eu/micado_deployment).

