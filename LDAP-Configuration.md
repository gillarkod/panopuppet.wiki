## Introduction

These are setup steps for using pano with Microsoft Active Directory which is an LDAP server. You could also use these steps to get pano working with other LDAP servers.

This works with panopuppet V1.4; I need to try it out with v0.x as we use that too.

I worked this out myself, so please correct any assumptions or errors!

## Pano, django framework and user authentication

Pano uses the django framework which provides user authentication and different levels of access.

django-auth-ldap provides the ldap authentication.

When installing pano, you should create a local admin user (see pano install instructions). Once we have that, we can access the django user admin page for users: http://site/puppetadmin

Login to that as the admin user, and then click on Users. You will see the admin user.

When you login to pano as an LDAP user, the django framework will create a new user within Django and populate all the fields such as name, email, etc, from the LDAP attributes. You can check that with the link above.

## Mapping django user access levels in pano

The django permissions are Active, Staff and Superuser; you can see these if you look at the admin user at the puppetadmin url.

Here are the django to pano mappings in the config.yaml:

```
Active: LDAP_ALLOW_GRP
Staff: LDAP_STAFF_GRP
Superuser: LDAP_SUPERUSER_GRP
```

I mapped all three of these security levels to get full admin access; you might want to experiment if you want less privileges.

## LDAP groups, pano and django

To allow the user to be provisioned in django, we need to pick groups from AD and map these to the levels of access in django/pano. 

The problem is mapping a group you identify in AD with the cn required by django. For example group 'UNIX Server Support' has cn:

```
'CN=UNIX Server Support,OU=Administrative,OU=Groups,OU=Enterprise,DC=company,DC=co,DC=uk'.
```

How would you work that out?

Since these group names don't have the full cn when you look at them in MS Active Directory Users and Computers, we need to dig around in LDAP to find out what they are. I did it this way. Note that you can remove memberof if you want to see all LDAP attributes.

```
# ldapsearch -o ldif-wrap=no -LLL -h ukdc1 -D "LDAP Search" -w "password" -b "dc=company,dc=co,dc=uk" -s sub "(&(objectclass=User)(sAMAccountName=johns))" memberof
dn: CN=John Smith,OU=TSC,OU=Standard,OU=Users,OU=UK,DC=company,DC=co,DC=uk
memberOf: CN=UNIX Server Support,OU=Administrative,OU=Groups,OU=Enterprise,DC=company,DC=co,DC=uk
memberOf: CN=UK UNIX Admins,OU=Administrative,OU=Groups,OU=Enterprise,DC=company,DC=co,DC=uk
memberOf: CN=Unix_Users,OU=Standard,OU=Groups,OU=Enterprise,DC=company,DC=co,DC=uk
```

So the ldap settings in config.yaml look like this:

```
# Or if you want ldap authentication uncomment this line and delete the one above
AUTH_METHOD: 'ldap'
LDAP_SERVER: 'ldap://ukdc1.company.co.uk'
LDAP_BIND_DN: 'LDAP Search'
LDAP_BIND_PW: 'password'
LDAP_USEARCH_PATH: 'OU=TSC,OU=Standard,OU=Users,OU=UK,DC=company,DC=co,DC=uk'
LDAP_FILTER: "(&(objectClass=User)(sAMAccountName=%(user)s))"
LDAP_GSEARCH_PATH: 'OU=UK,DC=company,DC=co,DC=uk'
LDAP_ALLOW_GRP: 'CN=UNIX Server Support,OU=Administrative,OU=Groups,OU=Enterprise,DC=company,DC=co,DC=uk'
LDAP_DENY_GRP:

# If you have multiple groups you want to specify use a HASH, a string is sufficient if you just have one group.
LDAP_SUPERUSER_GRP: 'CN=UNIX Server Support,OU=Administrative,OU=Groups,OU=Enterprise,DC=company,DC=co,DC=uk'
LDAP_STAFF_GRP:
  - 'CN=UNIX Server Support,OU=Administrative,OU=Groups,OU=Enterprise,DC=company,DC=co,DC=uk'
```

## LDAP search filter

The ldap search filter can be adapted (LDAP_FILTER); you can try different ldap attributes to search on until you are able to pick out user records from ldap. samAccountName works for us. 

For pano v0.x this variable does not exist; instead find file puppet/settings.py, and set it here:

```
    AUTH_LDAP_USER_SEARCH = LDAPSearch(LDAP_USEARCH_PATH,
                                       ldap.SCOPE_SUBTREE, "(sAMAccountName=%(user)s)")
#                                       ldap.SCOPE_SUBTREE, "(name=%(user)s)")
```

For v0.x I was not getting the staff and superuser status fields ticked in the django user admin, so I bypassed this by setting ENABLE_PERMISSIONS: false in the config.yaml. We don't need this so I can live with this. The user documentation does say you need to go and set staff and superuser manually: https://github.com/propyless/panopuppet/blob/v0.x-dev/README.md#ldap-permissions.

## Debugging

You can debug it by enabling the pano DEBUG settings in config.yaml and checking the debug in the apache pano logs (/var/log/httpd, etc).

You can also determine what LDAP settings are available in pano by looking at the setup.py.