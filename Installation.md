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

## Plugin Installation
* From your Crucible Admin menu click on _Find New Add-ons_
* Search for _Advanced Ldap For Crucible_
* Click on _Install_

