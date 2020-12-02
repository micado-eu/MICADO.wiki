# Configuring Weblate for translations

## Configure git

1. Go to the git url and create a new repository.
2. Go to the new repository > settings > webhooks
3. Create a new webhook that notifies Weblate when a push has happened.
4. Set the MICADO_GIT_URL environment variable for the backend code to the new repo: http://<user>:<password>@git:3000/<repo>.git
5. Now call the 'upload translations' to force the backend to initialize the repo and generate the json files.
6. Check if the git repo now contains json files for all the components.


## Create project in Weblate

A project has to be created to store all the different components and their translations.
Be sure to make the 'Source language' the same as the base language used in the software.

## Create components

We have to create a component for every json file we generated. Luckily we only have to create 1 component by hand and the rest can be automatically generated.

1. Create a component for 'topic'.
2. Add the git repository we created before.
3. Choose JSON format and set the file mask to topic.*.json
4. Disable edit base language file and disable adding new language translations.

Now that we created our component we can automatically generate all the other components:

1. Open the 'topic' component > Manage > Addons
2. Component discovery > Install
3. Use the following regex: `(?P<component>[^/]*)\.(?P<language>[^/.]*)\.json` and for the base language file `{{ component }}.en.json`
4. Save

From now on, weblate can be used to translate the components.


