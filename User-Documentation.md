# Installation
## Plugin Installation
* From your Crucible Admin menu click on _Find New Add-ons_
* Search for _Advanced Ldap For Crucible_
* Click on _Install_
 
## Database creation
Advanced Ldap For Crucible plugin needs its own database for persistent data.
It can be created in the same way as the Crucible database.
The name of the database instance is _crucibleadldb_

###POSTGRESQL
SQL commands for POSTGRESQL database:

    CREATE DATABASE crucibleadldb ENCODING 'UTF-8' OWNER <USERNAME>;
    GRANT ALL ON DATABASE crucibleadldb TO <USERNAME>;
###MySQL
SQL commands for MySQL database:

    CREATE DATABASE crucibleadldb CHARACTER SET utf8 COLLATE utf8_bin;
    GRANT ALL PRIVILEGES ON crucibleadldb.* TO '<USERNAME>'@'localhost' IDENTIFIED BY '<PASSWORD>';
    FLUSH PRIVILEGES;
