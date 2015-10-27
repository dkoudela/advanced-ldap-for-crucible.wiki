## Database creation
Advanced Ldap For Crucible plugin requires a database for its persistent data.
It can use the same database instance as the Crucible service or it can use its own instance.

If a database instance with a name _crucibleadldb_ is detected, it is automatically selected.

If there is no such database instance, the Crucible database instance is used.

Additionally, the connection to the database instance can be changed via _Database_ link from left admin menu bar:

[[images/ConfigurationLink02.png]]


### Creation of a separate Database instance (Optional)
It can be created in the same way as the Crucible database.
The name of the database instance is _crucibleadldb_

POSTGRESQL and MySQL database instances are created automatically, if the Crucible DB user has permissions for the database creation.

####Oracle
Oracle database instance has to be created by a Database administrator in the same way as the Crucible database instance.

The name of the database instance is:
* Global Database Name: _crucibleadldb_
* SID: _crucibleadld_

[[images/OracleDBCACreationDbId01.png]]

Guideline for [Oracle](https://confluence.atlassian.com/display/CRUCIBLE/Migrating+to+Oracle).

####Microsoft SQL
Microsoft SQL database instance has to be created by a Database administrator in the same way as the Crucible database instance.

The name of the database instance is _crucibleadldb_

Guideline for [Microsoft SQL](https://confluence.atlassian.com/display/CRUCIBLE/Migrating+to+SQL+Server)

####POSTGRESQL
SQL commands for POSTGRESQL database:

    CREATE DATABASE crucibleadldb ENCODING 'UTF-8' OWNER <USERNAME>;
    GRANT ALL ON DATABASE crucibleadldb TO <USERNAME>;
####MySQL
SQL commands for MySQL database:

    CREATE DATABASE crucibleadldb CHARACTER SET utf8 COLLATE utf8_bin;
    GRANT ALL PRIVILEGES ON crucibleadldb.* TO '<USERNAME>'@'localhost';
    FLUSH PRIVILEGES;


### Database connection change (Optional)
If you are not satisfied with the default database or you would like to return back to the defaults, you can do it via _Database_ tab:

[[images/DatabaseView01.png]]

If you click on the _Remove_ button, it will return to to default database settings, where the _crucibleadldb_ database instance is detected and automatically selected when found.

If you click on the _Edit_ button, it will lead you the edit page:

[[images/DatabaseEdit02.png]]

Now, you can specify _Database name_, _User Name_ and _Password_. Clicking on the _Test_ button verifies the configuration and enables the _Save_ button.
Afer that you can save the configuration.

_Cancel_ link will redirect you to the previous page without a change.

## Plugin Installation
* From your Crucible Admin menu click on _Find New Add-ons_
* Search for _Advanced Ldap For Crucible_
* Click on _Install_

