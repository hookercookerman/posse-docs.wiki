### . General Notes From One of the posse crew

> Yes. You need to decide on a field in the GSuite User Profile that will be mapped to roles in Teleport. For CloudPosse I created a custom profile section and a custom field called “roles”, but you should do what makes sense for you in the bigger picture of access control and least privilege.

> We start you off with 3 pre-defined roles: root who can do anything in Teleport or Kubernetes and can login as admin (who can sudo anything), admin who is the same except cannot alter Teleport, and view, who is like admin except can only view Kubernetes setting, not change them (but still can login to nodes as admin). You need to designate some profile information returned by your SAML service as mapping to 1 or more of these roles. Of course later you can tailor this much more.

> Download IDP metadata XML from your identity provider (GSuite option 2)
Use "https://${TELEPORT_PROXY_DOMAIN_NAME}/v1/webapi/saml/acs" as both ACS and Entity ID. Leave "Start URL" blank.
For CloudPosse GSuite:
Check "Signed Response"
Name ID: Basic Information => Primary Email
Name ID Format: EMAIL
Next => Add New Mapping
"groups", SAML, groups


> Name ID Primary Email, Name ID Format EMAIL

eu-west-1.corp.holidayfox.ninja

## Setting Keycloak

* Set ACS URL to https://keycloak.eu-west-2.corp.cathex.io/auth/realms/master/broker/cathex-saml/endpoint

* Set Entity ID to https://keycloak.eu-west-2.corp.cathex.io/auth/realms/master

* Leave Signed Response unchecked (edited)

* Name ID Primary Email, Name ID Format EMAIL

You do not need to download the IdP Metadata, it is the same as for Teleport

jeremy  3 months ago
You do not need to download the IdP Metadata, it is the same as for Teleport

### Output from running HELM gatekeeper

NOTES:
To setup inside keycloak

  1) Create client in Keycloak with protocol 'openid-connect' and access-type: 'confidential'
  2) Add a redirect URL to https://alertmanager.eu-west-1.corp.holidayfox.ninja/oauth/callback
  3) Get the client ID and secret

Accessing logs

  kubectl -n kube-system logs deployments/key-gate-alertmanager
