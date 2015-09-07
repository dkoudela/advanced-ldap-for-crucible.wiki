## Database creation
Advanced Ldap For Crucible plugin needs its own database for persistent data.

**The database instance has to be created before the plugin installation.**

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

