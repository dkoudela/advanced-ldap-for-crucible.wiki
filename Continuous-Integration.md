## Continuous Build
To prevent integration problems and detect code defects early, Advanced Ldap for Crucible plugin is continuously built by Travis Continuous Integration system.

**[Travis Continuous Integration system](https://travis-ci.org/dkoudela/advanced-ldap-for-crucible/builds)** builds every commit submitted to the repository.


If the build, is successful, the related commit is marked by a label:
> _ci-build-\<branch\>-\<date\>#\<build number\>_.

## Continuous Upload
Once the plugin is successfully built, the created artifacts are uploaded to the **[repository](http://www.davidkoudela.cz/github/AdvancedLdapForCrucible/target/snapshot/)**.

The **[repository](http://www.davidkoudela.cz/github/AdvancedLdapForCrucible/target/snapshot/)** contains directories created per each successfully build:
> _CiBuild\<build number\>\<branch\>_.