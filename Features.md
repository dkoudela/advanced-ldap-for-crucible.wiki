## Overview
Advanced Ldap for Crucible plugin provides missing functionality in Crucible, like: 
* LDAP group synchronization
* LDAP Paged search results

Such functionality is required in corporate environments to reduce manual administration workload when Crucible users are changing.

## Provided features
* Can synchronize LDAP groups according to predefined group filter.
* Can assign LDAP users to the synchronized groups.
* Can synchronize LDAP users of the filtered groups.
* All LDAP requests are paged LDAP requests based on Simple Paged Results (`RFC 2696 - IETF`).
* Can synchronize Nested LDAP groups
* Supports LDAP over SSL
* Log level controlled by UI

## Restrictions and Limitations
### General restrictions
* Does not synchronize users which are not part of the synchronized groups.
* Synchronized LDAP groups are displayed as a `built-in type`
* LDAP group names must be normalized to be excepted by Crucible (Group name can only contain alphanumeric, underscore, at ('@'), dot, dash or backslash)

### At the current plugin revision
* Users are only added to the groups; no user is removed from the group
* The plugin has to be used together with the Crucible built-in LDAP Authentication feature (used for user authentication)

## Release Notes
Release notes are described on the project [release page](https://github.com/dkoudela/advanced-ldap-for-crucible/releases)