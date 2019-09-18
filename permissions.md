## Note about Roles
This PR includes the installation of `oidc-role` and the use of the installed roles in `keycloak-gatekeeper`. These roles are meaningful to Kubernetes (primarily via the Kubernetes Dashboard) and Gatekeeper. They are:
- `kube-admin`: the most powerful role, able to do anything
- `power-user`: the role for most active users, allows viewing and editing most things, but does not allow administrative actions like creating accounts or viewing the contents of secrets. 
- `observer`: a safe role to give out, allows read-only privileges. 
- `user`: the role all authenticated users get.

Privileges are meant to be cumulative in Kubernetes, and this is supported by Keycloak granting users multiple roles.  These roles are mapped from SAML and Keycloak roles as follows:

- All users get the `user` role
- Users with the SAML role `view` get the Keycloak `SAML-user` role, which gives them the additional roles `qa` and `observer`
- Users with the SAML role `admin` get the Keycloak `SAML-admin` role, which gives all of the above roles, plus `power-user`
- Users with the SAML role `root` get the Keycloak `SAML-root` role, which gives all of the above roles plus `kube-admin` (plus additional roles for managing Keycloak).

**Important Note:** With the exception of the Kubernetes Dashboard, most of the resources protected by Gatekeeper do not have further fine-grained access controls enabled. Users able to reach the resource UI generally have administrative or power-user access regardless of how they got there. For this reason, Alertmanager, Grafana, Kibana, and Kubecost are limited to power-users and above. 

Of course, permissions can be easily changed. In addition, each resource has a resource-specific roll (e.g. `grafana` for Grafana) that can be manually assigned to individuals as needed for finer control. 



@erik has done this more than I have, but I think that Teleport provides the best way to manage permissions for people who do not need AWS permissions, which should be most people. (edited) 


jeremy  1 hour ago
Creating full AWS admins in just one environment is not hard, you just specify that 1 role in their user file in root:/conf/users/overrides/

erik  1 hour ago
we've recently done some more work on this. i think it would still be good to have a call with cathex to get everyone on the same page

erik  1 hour ago
also, to discuss SSO integration with this.

jeremy  1 hour ago
GitOps you manage via GitHub teams and Atlantis whitelists.