Technical activities
- evaluate the decommission  of WSO2 API manager and WSO2 identity server with a simpler and more integrated solution: potential evaluation of using keycloack with loopback integration and VUE integration
- language addition (at the moment we can choose between the predefined ones, but not add a new unless having to do a set of stuff by hand)
- update of version of framework and applications: GITEA (1.12.2 -> 1.14.3, Weblate (4.1.1-2 -> 4.7), RocketChat (3.7.1 -> 3.15.1), RASA (2.3.1 -> 2.7.1), PGroonga (2.2.6 -> 2.3.0), Loopback (2.7.0 -> 2.16.1), Quasar (1.14.0 -> 1.15.21) (VUE) not sure we want to pass to VUE3
- Kubernetes chart
- testing EIDAs integration
- testing eTranslation integration
- some monitoring of the containers state in the PA application
- adding proper logging in application
- code cleanup 


User testing feedback activities
- better translation workflow
- adding feedback from weblate in the PA application (adding the dashboard state of all components) since we do not have any hints from there
- adding preview of process in the PA application (migrant point of view to understand final look and feel)
- adding link to needed entities (if I need a document I need to be able to open a dialog in the process to add the document without going to settings)