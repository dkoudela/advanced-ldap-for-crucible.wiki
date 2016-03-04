## Crucible LDAP Authentication
Crucible LDAP authentication is used for user authentication and it is required right now to be configured.

Follow the setup according to the guideline [LDAP Authentication](https://confluence.atlassian.com/display/FISHEYE038/LDAP+Authentication) .

## Advanced Ldap Plugin
From admin menu left bar, click on _Configuration_ :

[[images/ConfigurationLink02.png]]

You will see an empty configuration page.
Insert appropriate values:

Attribute       | Description
--------------- | -------------------------------------------------------
URL             | The URL of the LDAP server, e.g. `ldap://localhost:389`. If no URL is provided, the plugin is inactive. If the protocol is set to `ldaps`, LDAP over SSL is used, Example: `ldaps://ldap.jumpcloud.com`
Base DN         | The base search space for users, e.g. `dc=example,dc=com`
User Filter     | The LDAP search for locating users, e.g. `uid=${USERNAME}`. The `${USERNAME}` variable is expanded to the username of the individual being authenticated. You can use a more complicated LDAP filter to allow only a subset of users, such as: `(&(uid=${USERNAME})(memberOf=fisheye))`.
UID attribute   | The name of the username attribute in objects matching the user filter.
Email attribute | The name of an attribute giving the user's email address.
User display name attribute | The name of an attribute giving the user's preferred name for displaying
Server Timeout | LDAP connection and response timeout in ms.
Synchronise Period | LDAP synchronization period in seconds. E.g. value `3600` means synchronization of groups and theirs users once an hour.
Ldap Page Size | The number of LDAP entries in one LDAP paged response to avoid  overloading the LDAP server.
Initial bind DN and password | Specify a user/password Crucible can use to do its initial bind.
User group names attribute | The name of an attribute giving the user's group membership. As a user can be part of multiple groups, this is multivalued attribute.
Group Filter | The LDAP search for locating groups, e.g. `(&(objectCategory=group)(sAMAccountName=Developers*))`. The filter must match exactly the groups which are expected to be synchronized. It is not recommended to synchronize all LDAP groups as this can be a large list.
GID attribute | The name of the group attribute in objects matching the group filter.
Group display name attribute | The name of an attribute giving the group's preferred name for displaying
Group user names attribute | The name of an attribute giving the group's user member. As a group can have multiple user members, this is multivalued attribute.
Enable Nested Groups | If true, groups can contain other groups. Enabling this option may degrade performance. Before enabling nested groups, please make sure that your directory server supports nested groups.
Log Level | Defines [Severity level](https://en.wikipedia.org/wiki/Java_logging_framework#Severity_level) of the plugin's logging framework. The selected level influences amount of log messages written to the log file. Default level is INFO.
Removing Users from Groups | If true, group memberships of removed LDAP users will be removed from Crucible. 


Example:

[[images/ConfigurationEdit04.png]]

Click on _Apply_ to save the configuration

Verify that the configuration has been saved by clicking again on _Configuration_ from admin menu left bar.
If it is not saved, consult [Troubleshooting](https://github.com/dkoudela/advanced-ldap-for-crucible/wiki/Troubleshooting) page.

Verify the plugin configuration by clicking on _Auth Test_ from admin menu left bar. 
Insert username and password of existing LDAP user and click on _Test_.
If the plugin configuration is correct, the user authentication (LDAP bind) should succeed.

Now, you can click on _Re-Sync_ on the Configuration page to manually trigger the groups and their users synchronization.

## Permission assignment
If the synchronization succeeded, you should see the LDAP groups on the Group page. The LDAP groups are displayed as `built-in type`. This is expected result.
The groups should contain the related LDAP users.

[[images/Groups01.png]]

At this point, you should modify or create a permission schema with expected permissions and add there the appropriate groups.

### Crucible Permissions

[[images/Permissions01.png]]

Since the users of the groups are automatically synchronized, the newcomers get the expected permissions based on the LDAP group assignment.

### FishEye Permissions
By default all groups have access to the repositories. The repository settings should look like:

[[images/Permissions02.png]]

If you have changed your default repository settings or if you do not use the defaults, verify you have set the appropriate groups permissions to the appropriate repositories:

The default settings:
[[images/Permissions04.png]]

The particular repository settings:
[[images/Permissions03.png]]
