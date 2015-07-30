## Crucible LDAP Authentication
Crucible LDAP authentication is used for user authentication and it is required right now to be configured.

Follow the setup according to the guideline [LDAP Authentication](https://confluence.atlassian.com/display/FISHEYE038/LDAP+Authentication) .

## Advanced Ldap Plugin
From admin menu left bar, click on _Configuration_ :

[[images/ConfigurationLink.png]]

You will see an empty configuration page.
Insert appropriate values:

Attribute       | Description
--------------- | -------------------------------------------------------
URL             | The URL of the LDAP server, e.g. ldap://localhost:389. If no URL is provided, the plugin is inactive.
Base DN         | The base search space for users, e.g. dc=example,dc=com
User Filter     | The LDAP search for locating users, e.g. uid=${USERNAME}. The ${USERNAME} variable is expanded to the username of the individual being authenticated. You can use a more complicated LDAP filter to allow only a subset of users, such as: (&(uid=${USERNAME})(memberOf=fisheye)).
UID attribute   | The name of the username attribute in objects matching the user filter.
Email attribute | Optional. The name of an attribute giving the user's email address.
Initial bind DN and password | Optional. If your LDAP server does not allow anonymous bind, then you need to specify a user FishEye can use to do its initial bind.



Example:

[[images/ConfigurationEdit02.png]]