# Installation
## Database creation
Advanced Ldap For Crucible plugin needs its own database for persistent data.

**The database instance has to be created before the plugin installation.**

It can be created in the same way as the Crucible database.
The name of the database instance is _crucibleadldb_

POSTGRESQL and MySQL database instances are created automatically, if the Crucible DB user has permissions for database creation.

####Oracle and Microsoft SQL
Oracle and Microsoft SQL database instances by Database administrator in the same way as the Crucible database instance.

The name of the database instance is _crucibleadldb_

Guideline for [Oracle](https://confluence.atlassian.com/display/CRUCIBLE/Migrating+to+Oracle) and [Microsoft SQL](https://confluence.atlassian.com/display/CRUCIBLE/Migrating+to+SQL+Server)

####POSTGRESQL
SQL commands for POSTGRESQL database:

    CREATE DATABASE crucibleadldb ENCODING 'UTF-8' OWNER <USERNAME>;
    GRANT ALL ON DATABASE crucibleadldb TO <USERNAME>;
####MySQL
SQL commands for MySQL database:

    CREATE DATABASE crucibleadldb CHARACTER SET utf8 COLLATE utf8_bin;
    GRANT ALL PRIVILEGES ON crucibleadldb.* TO '<USERNAME>'@'localhost' IDENTIFIED BY '<PASSWORD>';
    FLUSH PRIVILEGES;

## Plugin Installation
* From your Crucible Admin menu click on _Find New Add-ons_
* Search for _Advanced Ldap For Crucible_
* Click on _Install_

# Configuration

# Troubleshooting
**1. Cannot save the plugin configuration**

This happens when the plugin's database is not created or the Crucible user cannot access it.

Please uninstall the plugin and create the database according to [Database creation](https://github.com/dkoudela/advanced-ldap-for-crucible/wiki/User-Documentation#database-creation) and then install the plugin again.
