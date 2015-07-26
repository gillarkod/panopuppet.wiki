## LDAP Support
PanoPuppet can authenticate users via LDAP or by registering users in the django admin page.
The LDAP functionality can be tricky so I'd recommend have some kind of knowledge about your LDAP or Active Directory Servers.
There are many ways to configure it and the standard configuration set in PanoPuppet may not work for your environment.
If it doesn't work the way you wish I suggest reading this [page](https://pythonhosted.org/django-auth-ldap/) to get a better understanding of how you can configure it to work for your environment.

## QueryBuilder
PanoPuppet offers a neat querybuilder that allows you to create puppetdb queries with ease.
The querybuilder is from https://github.com/mistic100/jQuery-QueryBuilder and with a simple plugin
to parse and create puppetdb queries from the user's input data.