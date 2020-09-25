All the changes to the database will be made by changing the structure of your local DB and then commiting the changes to the backend repository. After starting your backend container, access the DB with  your preferred DB admin tool and make the changes. You will then have to acces the DB container by typing in your terminal
```
docker-compose exec  micado_db bash
```
This command will create a bash shell inside the DB container, where you can issue commands. The next step will be making a dump of your local DB, which can be done by typing the command
```
pg_dump -d micado -U micado -n micadoapp -c -b --if-exists -x -O --no-tablespaces --inserts -f micado.sql
```
inside the container. This will create a file inside the container, called micado.sql, which contains the dump of the entire DB. Exit the container by typing `exit` and then use the following command to transfer the dump file to your host machine
```
docker cp backend_micado_db_1_ff9306ff5533:/micado.sql Micado_DB_Schema.sql
```
This will transfer the micado.sql file in your current directory and rename it Micado_DB_Schema.sql. Once you have done that, make a copy of the Micado_DB_Schema.sql.txt that can be found in the db_init folder and move it to the same location of the Micado_DB_Schema.sql you obtained from the dump. Before doing anything else, open your dump file and delete every instance of `micadoapp.`, which you can do by using the find and replace tool.

**Note**: it's important to remember the dot `.` at the end of micadoapp in order to obtain the correct diffs.
 
You can then make the diffs between the two files by typing
```
diff -u Micado_DB_Schema.sql.txt Micado_DB_Schema.sql > diffs.sql
```
This will create a file called diffs.sql in your current directory. Now open the diffs file and you will see a minus or a plus sign at the beginning of the lines. A minus sign means that the lines have been removed, so go to the Micado_DB_Schema.sql.txt file and remove said lines, while a plus sign means that those lines have been added, so copy them and paste them in the Micado_DB_Schema.sql.txt file. 

**Note**: the first part of the diffs file will be filled with `ALTER TABLE IF EXISTS` or `DROP TABLE IF EXIST`, which are not needed, so be sure to skip adding this part.

Once everything is done, save the new modified Micado_DB_Schema.sql.txt file and put it in the db_init folder, overwriting the old one.
In order to see if everything worked correctly, delete the db_data folder, recreate it and restart the container to see if the new DB has all the changes you made.
Finally, you can commit the changes to the Micado_DB_Schema.sql.txt file to the backend repository.
