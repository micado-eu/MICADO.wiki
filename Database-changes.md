### Updating the Database Schema

All changes to the database schema should be made within the backend component of the MICADO project. Follow these steps to properly make and commit these changes:

1. **Modify Local Database**
   - Start your backend container:
     ```sh
     docker-compose up -d
     ```
   - Access the database with your preferred DB admin tool and make the necessary schema changes.

2. **Access the Database Container**
   - Open a bash shell inside the DB container:
     ```sh
     docker-compose exec micado_db bash
     ```

3. **Dump the Local Database**
   - Create a dump of your local database schema and data. This command will export the database named `micado`, using the `micado` user, including the `micadoapp` schema. The flags used are:
     - `-d micado`: Specifies the database name.
     - `-U micado`: Specifies the username.
     - `-n micadoapp`: Specifies the schema name.
     - `-c`: Includes commands to clean (drop) database objects before recreating them.
     - `-b`: Includes large objects.
     - `--if-exists`: Uses conditional commands to avoid errors if objects do not exist.
     - `-x`: Disables automatic cross-references to avoid dependencies.
     - `-O`: Ignores original object ownership.
     - `--no-tablespaces`: Excludes tablespace information.
     - `--inserts`: Uses INSERT statements instead of COPY for data.
     - `-f micado.sql`: Specifies the output file.
     ```sh
     pg_dump -d micado -U micado -n micadoapp -c -b --if-exists -x -O --no-tablespaces --inserts -f micado.sql
     ```
   - This will generate a `micado.sql` file inside the container.

4. **Transfer the Dump File to Host Machine**
   - Exit the container:
     ```sh
     exit
     ```
   - Transfer the dump file to your host machine:
     ```sh
     docker cp backend_micado_db_1_ff9306ff5533:/micado.sql Micado_DB_Schema.sql
     ```

5. **Prepare for Diff Comparison**
   - Make a copy of the existing `Micado_DB_Schema.sql.txt` file found in the `db_init` folder.
   - Move this copy to the same location as the newly obtained `Micado_DB_Schema.sql` file.

6. **Generate and Apply Diffs**
   - Using the obtained dump (`Micado_DB_Schema.sql`), generate a diff of the schema using a diff program of your choice (e.g., `diff`, `Meld`, `Beyond Compare`).
   - Remember to create two sets of changes:
     1. **Vanilla Deployment:** This file should include all changes necessary for a fresh installation of the database.
     2. **Patch Deployment:** This file should include only the incremental changes necessary to update an existing installation to the new schema.

7. **Save and Overwrite Schema File**
   - Save the modified `Micado_DB_Schema.sql.txt` file.
   - Move the updated file to the `db_init` folder, overwriting the old one.

8. **Test Changes**
    - Delete the `db_data` folder to reset the database:
      ```sh
      rm -rf db_data
      ```
    - Recreate the `db_data` folder and restart the container:
      ```sh
      docker-compose up -d
      ```

9. **Commit Changes**
    - Once confirmed that the new database schema works correctly, commit the changes to the `Micado_DB_Schema.sql.txt` file to the backend repository.

By following these steps, you ensure that all database schema updates are properly made and integrated into the MICADO backend project, maintaining consistency and reliability.