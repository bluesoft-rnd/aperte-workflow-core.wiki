This widget provides user list from LDAP V3 directory service. This implementation is based on [http://www.openldap.org/jldap Java LDAP] library. This widget looks exactly like [[Liferay UserData Widget]].


=== Configurable parameters ===

====== ip ======

LDAP server ip.

====== port ======

LDAP server port.

====== loginDN ======

LDAP server user login.

====== password ======

LDAP server user password.

====== searchBase ======

The base distinguished name to search from.

====== searchFilter ======

The search filter specifying the search criteria.

====== loginAttr ======

LDAP entry attribute used to obtain user login. Default value ''uid''.

====== descriptionAttr ======

LDAP entry attribute used to obtain user description. If no attribute is given or the attribute does not exist, ''loginAttr'' will be used as description. Default value is ''cn''.


====== required ======

If set to ''true'', one will be required to select user from the list.


=== Permissions ===

====== EDIT =======

If one does not have this permission this widget will be displayed as read only.


=== Example ===

