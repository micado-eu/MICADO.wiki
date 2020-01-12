MICADO development environment will run on machines operated by CSI Piemonte.

For security reasons only user internal to the company have access to these machines.

This raises the problem of how to manage to run integrations of development.

The development flow leverage on GIT and Docker adopting some strategies to ease the integration deployment.
## General deployment
Deployment strategy of MICADO make use of container's technology, this allows the project to identify and ship the various components in a organized and controlled way.

The deployment for MICADO is done using a docker-compose solution.

This due to ease of operation since setting up a kubernetes cluster was a too complex and costly approach for the development efforts; the container topology will be, nevertheless, convertible to a kubernetes deployment for a potential production environment.

The deployment artifacts are managed in the [MICADO deployment repository](https://github.com/micado-eu/micado_deployment)

## Front-end components
Front-end components are developed in Vue.js so require only a web server to be exposed to the outside