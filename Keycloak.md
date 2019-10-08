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

### Kops OIDC Config!

https://itnext.io/protect-kubernetes-dashboard-with-openid-connect-104b9e75e39c

```yaml
    oidcClientID: kubernetes-staging                                              
    oidcGroupsClaim: roles                                                        
    oidcGroupsPrefix: 'oidc:'                                                     
    oidcIssuerURL: https://keycloak.eu-west-2.corp.cathex.io/auth/realms/master   
    oidcUsernameClaim: email   
```

### Client Scopes

```shell
/**
 * Available variables: 
 * user - the current user
 * realm - the current realm
 * token - the current token
 * userSession - the current userSession
 * keycloakSession - the current userSession
 */

// Work around bug 
// https://issues.jboss.org/browse/KEYCLOAK-8954

// add current client-id to token audience
token.addAudience(token.getIssuedFor());

// return token issuer as dummy result assigned to iss again
token.getIssuer();
```
```text
Multivalued 
ONOFF
Token Claim Name 
iss
Claim JSON Type 
Add to ID token 
ONOFF
Add to access token 
ONOFF
Add to userinfo 
ONOFF
```





### Checka HELM LIST

alb-ingress                     3               Mon Jul 22 17:48:14 2019        DEPLOYED        aws-alb-ingress-controller-0.1.4        v1.0.1          kube-system 
cert-manager                    4               Mon Jul 22 17:46:42 2019        DEPLOYED        cert-manager-v0.7.0                     v0.7.0          cert-manager
cost-analyzer-model             3               Wed Jul 17 21:00:43 2019        DEPLOYED        raw-0.2.3                               0.2.3           monitoring  
dns                             4               Mon Jul 22 17:47:46 2019        DEPLOYED        external-dns-1.7.4                      0.5.13          kube-system 
fluentd-elasticsearch-aws       14              Mon Jul 22 17:47:34 2019        DEPLOYED        fluentd-kubernetes-aws-0.1.0            1.4.2           monitoring  
forecastle                      3               Mon Jul 22 17:49:25 2019        DEPLOYED        forecastle-v1.0.22                                      kube-system 
heapster                        3               Mon Jul 22 17:49:03 2019        DEPLOYED        heapster-0.2.10                         1.3.0           kube-system 
ingress                         5               Thu Jul 25 19:15:44 2019        DEPLOYED        nginx-ingress-0.25.1                    0.17.1          kube-system 
ingress-backend                 5               Thu Jul 25 19:15:40 2019        DEPLOYED        nginx-default-backend-0.3.0                             kube-system 
ingress-monitoring              4               Mon Jul 22 17:48:40 2019        DEPLOYED        monochart-0.10.0                        0.10.0          monitoring  
key-gate-alertmanager           32              Mon Jul 22 17:49:35 2019        DEPLOYED        keycloak-gatekeeper-1.2.1               4.8.0.Final     kube-system 
key-gate-dashboard              43              Mon Jul 22 17:49:33 2019        DEPLOYED        keycloak-gatekeeper-1.2.1               4.8.0.Final     kube-system 
key-gate-forecastle             38              Mon Jul 22 17:49:35 2019        DEPLOYED        keycloak-gatekeeper-1.2.1               4.8.0.Final     kube-system 
key-gate-grafana                32              Mon Jul 22 17:49:33 2019        DEPLOYED        keycloak-gatekeeper-1.2.1               4.8.0.Final     kube-system 
key-gate-kibana                 19              Mon Jul 22 17:49:33 2019        DEPLOYED        keycloak-gatekeeper-1.2.1               4.8.0.Final     kube-system 
key-gate-kubecost               29              Mon Jul 22 17:49:34 2019        DEPLOYED        keycloak-gatekeeper-1.2.1               4.8.0.Final     kube-system 
key-gate-prometheus             21              Mon Jul 22 17:49:34 2019        DEPLOYED        keycloak-gatekeeper-1.2.1               4.8.0.Final     kube-system 
keycloak                        6               Mon Jul 22 17:48:53 2019        DEPLOYED        keycloak-4.10.2                         5.0.0           kube-system 
kiam                            16              Mon Jul 22 19:31:38 2019        DEPLOYED        kiam-2.1.0                              3               kube-system 
kiam-tls                        17              Mon Jul 22 19:31:34 2019        DEPLOYED        raw-0.1.0                               0.1.0           kube-system 
kubecost                        10              Mon Jul 22 17:49:51 2019        DEPLOYED        cost-analyzer-1.32.0                    1.32.0          monitoring  
kubecost-dashboards             2               Wed May  8 04:51:17 2019        DEPLOYED        monochart-0.10.0                        0.10.0          monitoring  
kubernetes-dashboard            5               Mon Jul 22 17:49:15 2019        DEPLOYED        kubernetes-dashboard-0.10.0             1.10.0          kube-system 
oidc-role                       1               Wed May 22 16:46:08 2019        DEPLOYED        raw-0.2.3                               0.2.3           kube-system 
prometheus-operator             5               Tue Jul 23 01:53:06 2019        DEPLOYED        prometheus-operator-5.5.0               0.29.0          monitoring  
reloader                        4               Mon Jul 22 17:46:32 2019        DEPLOYED        reloader-v0.0.26                        v0.0.26         reloader    
teleport-auth                   5               Mon Jul 22 17:47:55 2019        DEPLOYED        teleport-ent-auth-0.1.0                 3.1.8           teleport    
teleport-proxy                  7               Mon Jul 22 17:48:05 2019        DEPLOYED        teleport-ent-proxy-0.3.0                3.2.2           teleport    
tls                             3               Mon Jul 22 17:48:25 2019        DEPLOYED        kube-lego-0.4.2                         v0.1.6          kube-system 


### Output from running HELM gatekeeper

NOTES:
To setup inside keycloak

  1) Create client in Keycloak with protocol 'openid-connect' and access-type: 'confidential'
  2) Add a redirect URL to https://alertmanager.eu-west-1.corp.holidayfox.ninja/oauth/callback
  3) Get the client ID and secret

Accessing logs

  kubectl -n kube-system logs deployments/key-gate-alertmanager

### NOTES
```yaml
  kubeAPIServer:                                                                  
    admissionControl:                 
    - NamespaceLifecycle           
    - LimitRanger                  
    - ServiceAccount               
    - DefaultStorageClass          
    - DefaultTolerationSeconds     
    - MutatingAdmissionWebhook     
    - ValidatingAdmissionWebhook 
    - ResourceQuota              
    - NodeRestriction               
    - Priority                      
    - Initializers                  
    - DenyEscalatingExec                                                       
    anonymousAuth: false                                                       
    authorizationMode: RBAC                                                    
    oidcClientID: kubernetes-staging                                           
    oidcGroupsClaim: roles                                                     
    oidcGroupsPrefix: 'oidc:'                                                  
    oidcIssuerURL: https://keycloak.eu-west-2.corp.cathex.io/auth/realms/master
    oidcUsernameClaim: email 
```
* you need to edit the cluster for dashboard not documented anywhere.

oidcClientID: kubernetes-staging                                                  
oidcGroupsClaim: roles  
oidcGroupsPrefix: 'oidc:'                                                     
oidcIssuerURL: https://keycloak.eu-west-2.corp.cathex.io/auth/realms/master       
oidcUsernameClaim: email 

### FULL HELM OUTPUT

 # Source: keycloak-gatekeeper/templates/service.yaml
+ apiVersion: v1
+ kind: Service
+ metadata:
+   name: key-gate-dashboard
+   labels:
+     app.kubernetes.io/name: key-gate-dashboard
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-dashboard
+     app.kubernetes.io/managed-by: Tiller
+ spec:
+   type: ClusterIP
+   ports:
+     - port: 80
+       targetPort: http
+       protocol: TCP
+       name: http
+   selector:
+     app.kubernetes.io/name: key-gate-dashboard
+     app.kubernetes.io/instance: key-gate-dashboard
kube-system, key-gate-dashboard, Deployment (apps) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/deployment.yaml
+ apiVersion: apps/v1
+ kind: Deployment
+ metadata:
+   name: key-gate-dashboard
+   labels:
+     app.kubernetes.io/name: key-gate-dashboard
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-dashboard
+     app.kubernetes.io/managed-by: Tiller
+     app.kubernetes.io/configuration-checksum: "842b8e6658039de056b597f16f58c7f19aba860dd168dfcb"
+     app.kubernetes.io/version: "4.8.0.Final"
+ spec:
+   replicas: 1
+   selector:
+     matchLabels:
+       app.kubernetes.io/name: key-gate-dashboard
+       app.kubernetes.io/instance: key-gate-dashboard
+   template:
+     metadata:
+       labels:
+         app.kubernetes.io/name: key-gate-dashboard
+         app.kubernetes.io/instance: key-gate-dashboard
+         app.kubernetes.io/version: "4.8.0.Final"
+       annotations:
+         checksum/config: "842b8e6658039de056b597f16f58c7f19aba860dd168dfcb"
+         prometheus.io/scrape: "true"
+         prometheus.io/path: "/oauth/metrics"
+         prometheus.io/port: "3000"
+     spec:
+       serviceAccountName: key-gate-dashboard
+       containers:
+         - name: keycloak-gatekeeper
+           image: "keycloak/keycloak-gatekeeper:5.0.0"
+           imagePullPolicy: IfNotPresent
+           args:
+             - --listen=0.0.0.0:3000
+             - --discovery-url=https://keycloak.eu-west-1.corp.holidayfox.ninja/auth/realms/master
+             - --client-id=$(CLIENT_ID)
+             - --client-secret=$(CLIENT_SECRET)
+             - --upstream-url=https://kubernetes-dashboard.kube-system.svc.cluster.local
+             - --skip-upstream-tls-verify=true
+             - --enable-default-deny=true
+             - --enable-logging=false
+             - --enable-refresh-tokens=true
+             - --enable-session-cookies=false
+             - --enable-encrypted-token
+             - --encryption-key=$(ENCRYPTION_KEY)
+             - --resources=uri=/*|roles=kube-admin,dashboard|require-any-role=true
+             - --scopes="roles"
+             - --enable-metrics
+           envFrom:
+             - secretRef:
+                 name: key-gate-dashboard
+                 optional: false
+           ports:
+             - name: http
+               containerPort: 3000
+               protocol: TCP
+           livenessProbe:
+             httpGet:
+               path: /oauth/health
+               port: http
+           readinessProbe:
+             httpGet:
+               path: /oauth/health
+               port: http
+           securityContext:
+             allowPrivilegeEscalation: false
+             readOnlyRootFilesystem: true
+             runAsNonRoot: true
+             runAsUser: 1000
+             runAsGroup: 1000
+           resources:
+             limits:
+               cpu: 100m
+               memory: 128Mi
+             requests:
+               cpu: 10m
+               memory: 10Mi
kube-system, key-gate-dashboard, Ingress (extensions) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/ingress.yaml
+ apiVersion: extensions/v1beta1
+ kind: Ingress
+ metadata:
+   name: key-gate-dashboard
+   labels:
+     app.kubernetes.io/name: key-gate-dashboard
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-dashboard
+     app.kubernetes.io/managed-by: Tiller
+   annotations:
+     external-dns.alpha.kubernetes.io/target: ingress.eu-west-1.corp.holidayfox.ninja
+     external-dns.alpha.kubernetes.io/ttl: "60"
+     forecastle.stakater.com/appName: Kubernetes Dashboard
+     forecastle.stakater.com/expose: "true"
+     kubernetes.io/ingress.class: nginx
+     kubernetes.io/tls-acme: "true"
+     nginx.ingress.kubernetes.io/proxy-buffer-size: 16k
+     
+ spec:
+   tls:
+     - hosts:
+         - "dashboard.eu-west-1.corp.holidayfox.ninja"
+       secretName: key-gate-dashboard-tls
+   rules:
+     - host: "dashboard.eu-west-1.corp.holidayfox.ninja"
+       http:
+         paths:
+           - path: /
+             backend:
+               serviceName: key-gate-dashboard
+               servicePort: http
kube-system, key-gate-dashboard, Secret (v1) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/secrets.yaml
+ apiVersion: v1
+ kind: Secret
+ metadata:
+   name: key-gate-dashboard
+   labels:
+     app.kubernetes.io/name: key-gate-dashboard
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-dashboard
+     app.kubernetes.io/managed-by: Tiller
+ data:
+   CLIENT_ID: "a3ViZXJuZXRlcw=="
+   CLIENT_SECRET: "QVFJQ0FIaFZNblRzb3Z0MEVlUk1qS2psTXdsT1hlVVp6SG9WNmQ1akxoR0JJREp0dEFFZFU2V3A4VDc0TkVabWMrdWE5bjkyQUFBQWd6Q0JnQVlKS29aSWh2Y05BUWNHb0hNd2NRSUJBREJzQmdrcWhraUc5dzBCQndFd0hnWUpZSVpJQVdVREJBRXVNQkVFREtPUDFDdE5pVXpVdDFwQVBBSUJFSUEvZVRyTnkrK1c5TEVlM0ZQZ2VyTFhVVDdlUmZ5NmhzZzRzd2hCamF6SHMweXRvOE0xR1ptbFpuVlZpSldtWVFscWx5NG83NEpqZDhkRjJGTHIwems1"
+   ENCRYPTION_KEY: "QVFJQ0FIaFZNblRzb3Z0MEVlUk1qS2psTXdsT1hlVVp6SG9WNmQ1akxoR0JJREp0dEFHUFhTUE0vVlJ2TUpmR29vN2g2Sjl3QUFBQWZqQjhCZ2txaGtpRzl3MEJCd2FnYnpCdEFnRUFNR2dHQ1NxR1NJYjNEUUVIQVRBZUJnbGdoa2dCWlFNRUFTNHdFUVFNVHFGL3pFdmdPNms3em1ubEFnRVFnRHU3TWJZb1JhcG9qaG9LSnBkT2Ixb3JXSG1wOWZyV2lCR1B2Y2syUVdlUU9yTzlUdWx5Tjh6M1lxcC9IbmQ4QzNjaWFGR25wRERQTUdBaHp3PT0="
kube-system, key-gate-dashboard, ServiceAccount (v1) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/rbac.yaml
+ apiVersion: v1
+ kind: ServiceAccount
+ metadata:
+   name: key-gate-dashboard
+   labels:
+     app.kubernetes.io/name: key-gate-dashboard
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-dashboard
+     app.kubernetes.io/managed-by: Tiller
+     app.kubernetes.io/version: "4.8.0.Final"
identified at least one change, exiting with non-zero exit code (detailed-exitcode parameter enabled)

********************

        Release was not present in Helm.  Diff will show entire contents as new.

********************
kube-system, key-gate-alertmanager, Service (v1) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/service.yaml
+ apiVersion: v1
+ kind: Service
+ metadata:
+   name: key-gate-alertmanager
+   labels:
+     app.kubernetes.io/name: key-gate-alertmanager
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-alertmanager
+     app.kubernetes.io/managed-by: Tiller
+ spec:
+   type: ClusterIP
+   ports:
+     - port: 80
+       targetPort: http
+       protocol: TCP
+       name: http
+   selector:
+     app.kubernetes.io/name: key-gate-alertmanager
+     app.kubernetes.io/instance: key-gate-alertmanager
kube-system, key-gate-alertmanager, Deployment (apps) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/deployment.yaml
+ apiVersion: apps/v1
+ kind: Deployment
+ metadata:
+   name: key-gate-alertmanager
+   labels:
+     app.kubernetes.io/name: key-gate-alertmanager
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-alertmanager
+     app.kubernetes.io/managed-by: Tiller
+     app.kubernetes.io/configuration-checksum: "50bf0fa94cc88ff83b005a384e18eb29d2a916db1be57d27"
+     app.kubernetes.io/version: "4.8.0.Final"
+ spec:
+   replicas: 1
+   selector:
+     matchLabels:
+       app.kubernetes.io/name: key-gate-alertmanager
+       app.kubernetes.io/instance: key-gate-alertmanager
+   template:
+     metadata:
+       labels:
+         app.kubernetes.io/name: key-gate-alertmanager
+         app.kubernetes.io/instance: key-gate-alertmanager
+         app.kubernetes.io/version: "4.8.0.Final"
+       annotations:
+         checksum/config: "50bf0fa94cc88ff83b005a384e18eb29d2a916db1be57d27"
+         prometheus.io/scrape: "true"
+         prometheus.io/path: "/oauth/metrics"
+         prometheus.io/port: "3000"
+     spec:
+       serviceAccountName: key-gate-alertmanager
+       containers:
+         - name: keycloak-gatekeeper
+           image: "keycloak/keycloak-gatekeeper:5.0.0"
+           imagePullPolicy: IfNotPresent
+           args:
+             - --listen=0.0.0.0:3000
+             - --discovery-url=https://keycloak.eu-west-1.corp.holidayfox.ninja/auth/realms/master
+             - --client-id=$(CLIENT_ID)
+             - --client-secret=$(CLIENT_SECRET)
+             - --upstream-url=http://prometheus-operator-alertmanager.monitoring.svc.cluster.local:9093
+             - --skip-upstream-tls-verify=true
+             - --enable-default-deny=true
+             - --enable-logging=false
+             - --enable-refresh-tokens=true
+             - --enable-session-cookies=false
+             - --enable-encrypted-token
+             - --encryption-key=$(ENCRYPTION_KEY)
+             - --resources=uri=/*|roles=user,alertmanager|require-any-role=true
+             - --scopes="roles"
+             - --enable-metrics
+           envFrom:
+             - secretRef:
+                 name: key-gate-alertmanager
+                 optional: false
+           ports:
+             - name: http
+               containerPort: 3000
+               protocol: TCP
+           livenessProbe:
+             httpGet:
+               path: /oauth/health
+               port: http
+           readinessProbe:
+             httpGet:
+               path: /oauth/health
+               port: http
+           securityContext:
+             allowPrivilegeEscalation: false
+             readOnlyRootFilesystem: true
+             runAsNonRoot: true
+             runAsUser: 1000
+             runAsGroup: 1000
+           resources:
+             limits:
+               cpu: 100m
+               memory: 128Mi
+             requests:
+               cpu: 10m
+               memory: 10Mi
kube-system, key-gate-alertmanager, Ingress (extensions) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/ingress.yaml
+ apiVersion: extensions/v1beta1
+ kind: Ingress
+ metadata:
+   name: key-gate-alertmanager
+   labels:
+     app.kubernetes.io/name: key-gate-alertmanager
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-alertmanager
+     app.kubernetes.io/managed-by: Tiller
+   annotations:
+     external-dns.alpha.kubernetes.io/target: ingress.eu-west-1.corp.holidayfox.ninja
+     external-dns.alpha.kubernetes.io/ttl: "60"
+     forecastle.stakater.com/appName: Alert Manager
+     forecastle.stakater.com/expose: "true"
+     kubernetes.io/ingress.class: nginx
+     kubernetes.io/tls-acme: "true"
+     nginx.ingress.kubernetes.io/proxy-buffer-size: 16k
+     
+ spec:
+   tls:
+     - hosts:
+         - "alertmanager.eu-west-1.corp.holidayfox.ninja"
+       secretName: key-gate-alertmanager-tls
+   rules:
+     - host: "alertmanager.eu-west-1.corp.holidayfox.ninja"
+       http:
+         paths:
+           - path: /
+             backend:
+               serviceName: key-gate-alertmanager
+               servicePort: http
kube-system, key-gate-alertmanager, Secret (v1) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/secrets.yaml
+ apiVersion: v1
+ kind: Secret
+ metadata:
+   name: key-gate-alertmanager
+   labels:
+     app.kubernetes.io/name: key-gate-alertmanager
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-alertmanager
+     app.kubernetes.io/managed-by: Tiller
+ data:
+   CLIENT_ID: "a3ViZXJuZXRlcw=="
+   CLIENT_SECRET: "QVFJQ0FIaFZNblRzb3Z0MEVlUk1qS2psTXdsT1hlVVp6SG9WNmQ1akxoR0JJREp0dEFFZFU2V3A4VDc0TkVabWMrdWE5bjkyQUFBQWd6Q0JnQVlKS29aSWh2Y05BUWNHb0hNd2NRSUJBREJzQmdrcWhraUc5dzBCQndFd0hnWUpZSVpJQVdVREJBRXVNQkVFREtPUDFDdE5pVXpVdDFwQVBBSUJFSUEvZVRyTnkrK1c5TEVlM0ZQZ2VyTFhVVDdlUmZ5NmhzZzRzd2hCamF6SHMweXRvOE0xR1ptbFpuVlZpSldtWVFscWx5NG83NEpqZDhkRjJGTHIwems1"
+   ENCRYPTION_KEY: "QVFJQ0FIaFZNblRzb3Z0MEVlUk1qS2psTXdsT1hlVVp6SG9WNmQ1akxoR0JJREp0dEFHUFhTUE0vVlJ2TUpmR29vN2g2Sjl3QUFBQWZqQjhCZ2txaGtpRzl3MEJCd2FnYnpCdEFnRUFNR2dHQ1NxR1NJYjNEUUVIQVRBZUJnbGdoa2dCWlFNRUFTNHdFUVFNVHFGL3pFdmdPNms3em1ubEFnRVFnRHU3TWJZb1JhcG9qaG9LSnBkT2Ixb3JXSG1wOWZyV2lCR1B2Y2syUVdlUU9yTzlUdWx5Tjh6M1lxcC9IbmQ4QzNjaWFGR25wRERQTUdBaHp3PT0="
kube-system, key-gate-alertmanager, ServiceAccount (v1) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/rbac.yaml
+ apiVersion: v1
+ kind: ServiceAccount
+ metadata:
+   name: key-gate-alertmanager
+   labels:
+     app.kubernetes.io/name: key-gate-alertmanager
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-alertmanager
+     app.kubernetes.io/managed-by: Tiller
+     app.kubernetes.io/version: "4.8.0.Final"
identified at least one change, exiting with non-zero exit code (detailed-exitcode parameter enabled)

********************

        Release was not present in Helm.  Diff will show entire contents as new.

********************
kube-system, key-gate-forecastle, Deployment (apps) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/deployment.yaml
+ apiVersion: apps/v1
+ kind: Deployment
+ metadata:
+   name: key-gate-forecastle
+   labels:
+     app.kubernetes.io/name: key-gate-forecastle
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-forecastle
+     app.kubernetes.io/managed-by: Tiller
+     app.kubernetes.io/configuration-checksum: "230783abc1fb1036db28bece04465c0792a7200ec9c235a3"
+     app.kubernetes.io/version: "4.8.0.Final"
+ spec:
+   replicas: 1
+   selector:
+     matchLabels:
+       app.kubernetes.io/name: key-gate-forecastle
+       app.kubernetes.io/instance: key-gate-forecastle
+   template:
+     metadata:
+       labels:
+         app.kubernetes.io/name: key-gate-forecastle
+         app.kubernetes.io/instance: key-gate-forecastle
+         app.kubernetes.io/version: "4.8.0.Final"
+       annotations:
+         checksum/config: "230783abc1fb1036db28bece04465c0792a7200ec9c235a3"
+         prometheus.io/scrape: "true"
+         prometheus.io/path: "/oauth/metrics"
+         prometheus.io/port: "3000"
+     spec:
+       serviceAccountName: key-gate-forecastle
+       containers:
+         - name: keycloak-gatekeeper
+           image: "keycloak/keycloak-gatekeeper:5.0.0"
+           imagePullPolicy: IfNotPresent
+           args:
+             - --listen=0.0.0.0:3000
+             - --discovery-url=https://keycloak.eu-west-1.corp.holidayfox.ninja/auth/realms/master
+             - --client-id=$(CLIENT_ID)
+             - --client-secret=$(CLIENT_SECRET)
+             - --upstream-url=http://forecastle.kube-system.svc.cluster.local
+             - --skip-upstream-tls-verify=false
+             - --enable-default-deny=true
+             - --enable-logging=false
+             - --enable-refresh-tokens=true
+             - --enable-session-cookies=false
+             - --enable-encrypted-token
+             - --encryption-key=$(ENCRYPTION_KEY)
+             - --resources=uri=/*|roles=kube-admin,user,portal|require-any-role=true
+             - --scopes="roles"
+             - --enable-metrics
+           envFrom:
+             - secretRef:
+                 name: key-gate-forecastle
+                 optional: false
+           ports:
+             - name: http
+               containerPort: 3000
+               protocol: TCP
+           livenessProbe:
+             httpGet:
+               path: /oauth/health
+               port: http
+           readinessProbe:
+             httpGet:
+               path: /oauth/health
+               port: http
+           securityContext:
+             allowPrivilegeEscalation: false
+             readOnlyRootFilesystem: true
+             runAsNonRoot: true
+             runAsUser: 1000
+             runAsGroup: 1000
+           resources:
+             limits:
+               cpu: 100m
+               memory: 128Mi
+             requests:
+               cpu: 10m
+               memory: 10Mi
kube-system, key-gate-forecastle, Ingress (extensions) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/ingress.yaml
+ apiVersion: extensions/v1beta1
+ kind: Ingress
+ metadata:
+   name: key-gate-forecastle
+   labels:
+     app.kubernetes.io/name: key-gate-forecastle
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-forecastle
+     app.kubernetes.io/managed-by: Tiller
+   annotations:
+     external-dns.alpha.kubernetes.io/target: ingress.eu-west-1.corp.holidayfox.ninja
+     external-dns.alpha.kubernetes.io/ttl: "60"
+     kubernetes.io/ingress.class: nginx
+     kubernetes.io/tls-acme: "true"
+     nginx.ingress.kubernetes.io/proxy-buffer-size: 16k
+     
+ spec:
+   tls:
+     - hosts:
+         - "portal.eu-west-1.corp.holidayfox.ninja"
+       secretName: key-gate-forecastle-tls
+   rules:
+     - host: "portal.eu-west-1.corp.holidayfox.ninja"
+       http:
+         paths:
+           - path: /
+             backend:
+               serviceName: key-gate-forecastle
+               servicePort: http
kube-system, key-gate-forecastle, Secret (v1) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/secrets.yaml
+ apiVersion: v1
+ kind: Secret
+ metadata:
+   name: key-gate-forecastle
+   labels:
+     app.kubernetes.io/name: key-gate-forecastle
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-forecastle
+     app.kubernetes.io/managed-by: Tiller
+ data:
+   CLIENT_ID: "a3ViZXJuZXRlcw=="
+   CLIENT_SECRET: "QVFJQ0FIaFZNblRzb3Z0MEVlUk1qS2psTXdsT1hlVVp6SG9WNmQ1akxoR0JJREp0dEFFZFU2V3A4VDc0TkVabWMrdWE5bjkyQUFBQWd6Q0JnQVlKS29aSWh2Y05BUWNHb0hNd2NRSUJBREJzQmdrcWhraUc5dzBCQndFd0hnWUpZSVpJQVdVREJBRXVNQkVFREtPUDFDdE5pVXpVdDFwQVBBSUJFSUEvZVRyTnkrK1c5TEVlM0ZQZ2VyTFhVVDdlUmZ5NmhzZzRzd2hCamF6SHMweXRvOE0xR1ptbFpuVlZpSldtWVFscWx5NG83NEpqZDhkRjJGTHIwems1"
+   ENCRYPTION_KEY: "QVFJQ0FIaFZNblRzb3Z0MEVlUk1qS2psTXdsT1hlVVp6SG9WNmQ1akxoR0JJREp0dEFHUFhTUE0vVlJ2TUpmR29vN2g2Sjl3QUFBQWZqQjhCZ2txaGtpRzl3MEJCd2FnYnpCdEFnRUFNR2dHQ1NxR1NJYjNEUUVIQVRBZUJnbGdoa2dCWlFNRUFTNHdFUVFNVHFGL3pFdmdPNms3em1ubEFnRVFnRHU3TWJZb1JhcG9qaG9LSnBkT2Ixb3JXSG1wOWZyV2lCR1B2Y2syUVdlUU9yTzlUdWx5Tjh6M1lxcC9IbmQ4QzNjaWFGR25wRERQTUdBaHp3PT0="
kube-system, key-gate-forecastle, ServiceAccount (v1) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/rbac.yaml
+ apiVersion: v1
+ kind: ServiceAccount
+ metadata:
+   name: key-gate-forecastle
+   labels:
+     app.kubernetes.io/name: key-gate-forecastle
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-forecastle
+     app.kubernetes.io/managed-by: Tiller
+     app.kubernetes.io/version: "4.8.0.Final"
kube-system, key-gate-forecastle, Service (v1) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/service.yaml
+ apiVersion: v1
+ kind: Service
+ metadata:
+   name: key-gate-forecastle
+   labels:
+     app.kubernetes.io/name: key-gate-forecastle
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-forecastle
+     app.kubernetes.io/managed-by: Tiller
+ spec:
+   type: ClusterIP
+   ports:
+     - port: 80
+       targetPort: http
+       protocol: TCP
+       name: http
+   selector:
+     app.kubernetes.io/name: key-gate-forecastle
+     app.kubernetes.io/instance: key-gate-forecastle
identified at least one change, exiting with non-zero exit code (detailed-exitcode parameter enabled)

********************

        Release was not present in Helm.  Diff will show entire contents as new.

********************
kube-system, key-gate-grafana, Secret (v1) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/secrets.yaml
+ apiVersion: v1
+ kind: Secret
+ metadata:
+   name: key-gate-grafana
+   labels:
+     app.kubernetes.io/name: key-gate-grafana
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-grafana
+     app.kubernetes.io/managed-by: Tiller
+ data:
+   CLIENT_ID: "a3ViZXJuZXRlcw=="
+   CLIENT_SECRET: "QVFJQ0FIaFZNblRzb3Z0MEVlUk1qS2psTXdsT1hlVVp6SG9WNmQ1akxoR0JJREp0dEFFZFU2V3A4VDc0TkVabWMrdWE5bjkyQUFBQWd6Q0JnQVlKS29aSWh2Y05BUWNHb0hNd2NRSUJBREJzQmdrcWhraUc5dzBCQndFd0hnWUpZSVpJQVdVREJBRXVNQkVFREtPUDFDdE5pVXpVdDFwQVBBSUJFSUEvZVRyTnkrK1c5TEVlM0ZQZ2VyTFhVVDdlUmZ5NmhzZzRzd2hCamF6SHMweXRvOE0xR1ptbFpuVlZpSldtWVFscWx5NG83NEpqZDhkRjJGTHIwems1"
+   ENCRYPTION_KEY: "QVFJQ0FIaFZNblRzb3Z0MEVlUk1qS2psTXdsT1hlVVp6SG9WNmQ1akxoR0JJREp0dEFHUFhTUE0vVlJ2TUpmR29vN2g2Sjl3QUFBQWZqQjhCZ2txaGtpRzl3MEJCd2FnYnpCdEFnRUFNR2dHQ1NxR1NJYjNEUUVIQVRBZUJnbGdoa2dCWlFNRUFTNHdFUVFNVHFGL3pFdmdPNms3em1ubEFnRVFnRHU3TWJZb1JhcG9qaG9LSnBkT2Ixb3JXSG1wOWZyV2lCR1B2Y2syUVdlUU9yTzlUdWx5Tjh6M1lxcC9IbmQ4QzNjaWFGR25wRERQTUdBaHp3PT0="
kube-system, key-gate-grafana, ServiceAccount (v1) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/rbac.yaml
+ apiVersion: v1
+ kind: ServiceAccount
+ metadata:
+   name: key-gate-grafana
+   labels:
+     app.kubernetes.io/name: key-gate-grafana
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-grafana
+     app.kubernetes.io/managed-by: Tiller
+     app.kubernetes.io/version: "4.8.0.Final"
kube-system, key-gate-grafana, Service (v1) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/service.yaml
+ apiVersion: v1
+ kind: Service
+ metadata:
+   name: key-gate-grafana
+   labels:
+     app.kubernetes.io/name: key-gate-grafana
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-grafana
+     app.kubernetes.io/managed-by: Tiller
+ spec:
+   type: ClusterIP
+   ports:
+     - port: 80
+       targetPort: http
+       protocol: TCP
+       name: http
+   selector:
+     app.kubernetes.io/name: key-gate-grafana
+     app.kubernetes.io/instance: key-gate-grafana
kube-system, key-gate-grafana, Deployment (apps) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/deployment.yaml
+ apiVersion: apps/v1
+ kind: Deployment
+ metadata:
+   name: key-gate-grafana
+   labels:
+     app.kubernetes.io/name: key-gate-grafana
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-grafana
+     app.kubernetes.io/managed-by: Tiller
+     app.kubernetes.io/configuration-checksum: "5f6427de448e02f7b05df710696c5bd3b6e31da98484a4fd"
+     app.kubernetes.io/version: "4.8.0.Final"
+ spec:
+   replicas: 1
+   selector:
+     matchLabels:
+       app.kubernetes.io/name: key-gate-grafana
+       app.kubernetes.io/instance: key-gate-grafana
+   template:
+     metadata:
+       labels:
+         app.kubernetes.io/name: key-gate-grafana
+         app.kubernetes.io/instance: key-gate-grafana
+         app.kubernetes.io/version: "4.8.0.Final"
+       annotations:
+         checksum/config: "5f6427de448e02f7b05df710696c5bd3b6e31da98484a4fd"
+         prometheus.io/scrape: "true"
+         prometheus.io/path: "/oauth/metrics"
+         prometheus.io/port: "3000"
+     spec:
+       serviceAccountName: key-gate-grafana
+       containers:
+         - name: keycloak-gatekeeper
+           image: "keycloak/keycloak-gatekeeper:5.0.0"
+           imagePullPolicy: IfNotPresent
+           args:
+             - --listen=0.0.0.0:3000
+             - --discovery-url=https://keycloak.eu-west-1.corp.holidayfox.ninja/auth/realms/master
+             - --client-id=$(CLIENT_ID)
+             - --client-secret=$(CLIENT_SECRET)
+             - --upstream-url=http://prometheus-operator-grafana.monitoring.svc.cluster.local
+             - --skip-upstream-tls-verify=true
+             - --enable-default-deny=true
+             - --enable-logging=false
+             - --enable-refresh-tokens=true
+             - --enable-session-cookies=false
+             - --enable-encrypted-token
+             - --encryption-key=$(ENCRYPTION_KEY)
+             - --resources=uri=/*|roles=user,grafana|require-any-role=true
+             - --scopes="roles"
+             - --enable-metrics
+             - --enable-token-header=false
+             - --enable-authorization-header=false
+             - --enable-authorization-cookies=false
+           envFrom:
+             - secretRef:
+                 name: key-gate-grafana
+                 optional: false
+           ports:
+             - name: http
+               containerPort: 3000
+               protocol: TCP
+           livenessProbe:
+             httpGet:
+               path: /oauth/health
+               port: http
+           readinessProbe:
+             httpGet:
+               path: /oauth/health
+               port: http
+           securityContext:
+             allowPrivilegeEscalation: false
+             readOnlyRootFilesystem: true
+             runAsNonRoot: true
+             runAsUser: 1000
+             runAsGroup: 1000
+           resources:
+             limits:
+               cpu: 100m
+               memory: 128Mi
+             requests:
+               cpu: 10m
+               memory: 10Mi
kube-system, key-gate-grafana, Ingress (extensions) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/ingress.yaml
+ apiVersion: extensions/v1beta1
+ kind: Ingress
+ metadata:
+   name: key-gate-grafana
+   labels:
+     app.kubernetes.io/name: key-gate-grafana
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-grafana
+     app.kubernetes.io/managed-by: Tiller
+   annotations:
+     external-dns.alpha.kubernetes.io/target: ingress.eu-west-1.corp.holidayfox.ninja
+     external-dns.alpha.kubernetes.io/ttl: "60"
+     forecastle.stakater.com/appName: Grafana
+     forecastle.stakater.com/expose: "true"
+     kubernetes.io/ingress.class: nginx
+     kubernetes.io/tls-acme: "true"
+     nginx.ingress.kubernetes.io/proxy-buffer-size: 16k
+     
+ spec:
+   tls:
+     - hosts:
+         - "grafana.eu-west-1.corp.holidayfox.ninja"
+       secretName: key-gate-grafana-tls
+   rules:
+     - host: "grafana.eu-west-1.corp.holidayfox.ninja"
+       http:
+         paths:
+           - path: /
+             backend:
+               serviceName: key-gate-grafana
+               servicePort: http
identified at least one change, exiting with non-zero exit code (detailed-exitcode parameter enabled)

********************

        Release was not present in Helm.  Diff will show entire contents as new.

********************
kube-system, key-gate-kubecost, Secret (v1) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/secrets.yaml
+ apiVersion: v1
+ kind: Secret
+ metadata:
+   name: key-gate-kubecost
+   labels:
+     app.kubernetes.io/name: key-gate-kubecost
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-kubecost
+     app.kubernetes.io/managed-by: Tiller
+ data:
+   CLIENT_ID: "a3ViZXJuZXRlcw=="
+   CLIENT_SECRET: "QVFJQ0FIaFZNblRzb3Z0MEVlUk1qS2psTXdsT1hlVVp6SG9WNmQ1akxoR0JJREp0dEFFZFU2V3A4VDc0TkVabWMrdWE5bjkyQUFBQWd6Q0JnQVlKS29aSWh2Y05BUWNHb0hNd2NRSUJBREJzQmdrcWhraUc5dzBCQndFd0hnWUpZSVpJQVdVREJBRXVNQkVFREtPUDFDdE5pVXpVdDFwQVBBSUJFSUEvZVRyTnkrK1c5TEVlM0ZQZ2VyTFhVVDdlUmZ5NmhzZzRzd2hCamF6SHMweXRvOE0xR1ptbFpuVlZpSldtWVFscWx5NG83NEpqZDhkRjJGTHIwems1"
+   ENCRYPTION_KEY: "QVFJQ0FIaFZNblRzb3Z0MEVlUk1qS2psTXdsT1hlVVp6SG9WNmQ1akxoR0JJREp0dEFHUFhTUE0vVlJ2TUpmR29vN2g2Sjl3QUFBQWZqQjhCZ2txaGtpRzl3MEJCd2FnYnpCdEFnRUFNR2dHQ1NxR1NJYjNEUUVIQVRBZUJnbGdoa2dCWlFNRUFTNHdFUVFNVHFGL3pFdmdPNms3em1ubEFnRVFnRHU3TWJZb1JhcG9qaG9LSnBkT2Ixb3JXSG1wOWZyV2lCR1B2Y2syUVdlUU9yTzlUdWx5Tjh6M1lxcC9IbmQ4QzNjaWFGR25wRERQTUdBaHp3PT0="
kube-system, key-gate-kubecost, ServiceAccount (v1) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/rbac.yaml
+ apiVersion: v1
+ kind: ServiceAccount
+ metadata:
+   name: key-gate-kubecost
+   labels:
+     app.kubernetes.io/name: key-gate-kubecost
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-kubecost
+     app.kubernetes.io/managed-by: Tiller
+     app.kubernetes.io/version: "4.8.0.Final"
kube-system, key-gate-kubecost, Service (v1) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/service.yaml
+ apiVersion: v1
+ kind: Service
+ metadata:
+   name: key-gate-kubecost
+   labels:
+     app.kubernetes.io/name: key-gate-kubecost
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-kubecost
+     app.kubernetes.io/managed-by: Tiller
+ spec:
+   type: ClusterIP
+   ports:
+     - port: 80
+       targetPort: http
+       protocol: TCP
+       name: http
+   selector:
+     app.kubernetes.io/name: key-gate-kubecost
+     app.kubernetes.io/instance: key-gate-kubecost
kube-system, key-gate-kubecost, Deployment (apps) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/deployment.yaml
+ apiVersion: apps/v1
+ kind: Deployment
+ metadata:
+   name: key-gate-kubecost
+   labels:
+     app.kubernetes.io/name: key-gate-kubecost
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-kubecost
+     app.kubernetes.io/managed-by: Tiller
+     app.kubernetes.io/configuration-checksum: "67d40a69cefab63c09ffac9fd11a28f8182b1425a9356f14"
+     app.kubernetes.io/version: "4.8.0.Final"
+ spec:
+   replicas: 1
+   selector:
+     matchLabels:
+       app.kubernetes.io/name: key-gate-kubecost
+       app.kubernetes.io/instance: key-gate-kubecost
+   template:
+     metadata:
+       labels:
+         app.kubernetes.io/name: key-gate-kubecost
+         app.kubernetes.io/instance: key-gate-kubecost
+         app.kubernetes.io/version: "4.8.0.Final"
+       annotations:
+         checksum/config: "67d40a69cefab63c09ffac9fd11a28f8182b1425a9356f14"
+         prometheus.io/scrape: "true"
+         prometheus.io/path: "/oauth/metrics"
+         prometheus.io/port: "3000"
+     spec:
+       serviceAccountName: key-gate-kubecost
+       containers:
+         - name: keycloak-gatekeeper
+           image: "keycloak/keycloak-gatekeeper:5.0.0"
+           imagePullPolicy: IfNotPresent
+           args:
+             - --listen=0.0.0.0:3000
+             - --discovery-url=https://keycloak.eu-west-1.corp.holidayfox.ninja/auth/realms/master
+             - --client-id=$(CLIENT_ID)
+             - --client-secret=$(CLIENT_SECRET)
+             - --upstream-url=http://kubecost-cost-analyzer.monitoring.svc.cluster.local:9090
+             - --skip-upstream-tls-verify=true
+             - --enable-default-deny=true
+             - --enable-logging=false
+             - --enable-refresh-tokens=true
+             - --enable-session-cookies=false
+             - --enable-encrypted-token
+             - --encryption-key=$(ENCRYPTION_KEY)
+             - --resources=uri=/*|roles=user,kubecost|require-any-role=true
+             - --scopes="roles"
+             - --enable-metrics
+             - --enable-token-header=false
+             - --enable-authorization-header=false
+             - --enable-authorization-cookies=false
+           envFrom:
+             - secretRef:
+                 name: key-gate-kubecost
+                 optional: false
+           ports:
+             - name: http
+               containerPort: 3000
+               protocol: TCP
+           livenessProbe:
+             httpGet:
+               path: /oauth/health
+               port: http
+           readinessProbe:
+             httpGet:
+               path: /oauth/health
+               port: http
+           securityContext:
+             allowPrivilegeEscalation: false
+             readOnlyRootFilesystem: true
+             runAsNonRoot: true
+             runAsUser: 1000
+             runAsGroup: 1000
+           resources:
+             limits:
+               cpu: 100m
+               memory: 128Mi
+             requests:
+               cpu: 10m
+               memory: 10Mi
kube-system, key-gate-kubecost, Ingress (extensions) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/ingress.yaml
+ apiVersion: extensions/v1beta1
+ kind: Ingress
+ metadata:
+   name: key-gate-kubecost
+   labels:
+     app.kubernetes.io/name: key-gate-kubecost
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-kubecost
+     app.kubernetes.io/managed-by: Tiller
+   annotations:
+     external-dns.alpha.kubernetes.io/target: ingress.eu-west-1.corp.holidayfox.ninja
+     external-dns.alpha.kubernetes.io/ttl: "60"
+     forecastle.stakater.com/appName: Kubecost
+     forecastle.stakater.com/expose: "true"
+     kubernetes.io/ingress.class: nginx
+     kubernetes.io/tls-acme: "true"
+     nginx.ingress.kubernetes.io/proxy-buffer-size: 16k
+     
+ spec:
+   tls:
+     - hosts:
+         - "kubecost.eu-west-1.corp.holidayfox.ninja"
+       secretName: key-gate-kubecost-tls
+   rules:
+     - host: "kubecost.eu-west-1.corp.holidayfox.ninja"
+       http:
+         paths:
+           - path: /
+             backend:
+               serviceName: key-gate-kubecost
+               servicePort: http
identified at least one change, exiting with non-zero exit code (detailed-exitcode parameter enabled)

********************

        Release was not present in Helm.  Diff will show entire contents as new.

********************
kube-system, key-gate-prometheus, Secret (v1) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/secrets.yaml
+ apiVersion: v1
+ kind: Secret
+ metadata:
+   name: key-gate-prometheus
+   labels:
+     app.kubernetes.io/name: key-gate-prometheus
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-prometheus
+     app.kubernetes.io/managed-by: Tiller
+ data:
+   CLIENT_ID: "a3ViZXJuZXRlcw=="
+   CLIENT_SECRET: "QVFJQ0FIaFZNblRzb3Z0MEVlUk1qS2psTXdsT1hlVVp6SG9WNmQ1akxoR0JJREp0dEFFZFU2V3A4VDc0TkVabWMrdWE5bjkyQUFBQWd6Q0JnQVlKS29aSWh2Y05BUWNHb0hNd2NRSUJBREJzQmdrcWhraUc5dzBCQndFd0hnWUpZSVpJQVdVREJBRXVNQkVFREtPUDFDdE5pVXpVdDFwQVBBSUJFSUEvZVRyTnkrK1c5TEVlM0ZQZ2VyTFhVVDdlUmZ5NmhzZzRzd2hCamF6SHMweXRvOE0xR1ptbFpuVlZpSldtWVFscWx5NG83NEpqZDhkRjJGTHIwems1"
+   ENCRYPTION_KEY: "QVFJQ0FIaFZNblRzb3Z0MEVlUk1qS2psTXdsT1hlVVp6SG9WNmQ1akxoR0JJREp0dEFHUFhTUE0vVlJ2TUpmR29vN2g2Sjl3QUFBQWZqQjhCZ2txaGtpRzl3MEJCd2FnYnpCdEFnRUFNR2dHQ1NxR1NJYjNEUUVIQVRBZUJnbGdoa2dCWlFNRUFTNHdFUVFNVHFGL3pFdmdPNms3em1ubEFnRVFnRHU3TWJZb1JhcG9qaG9LSnBkT2Ixb3JXSG1wOWZyV2lCR1B2Y2syUVdlUU9yTzlUdWx5Tjh6M1lxcC9IbmQ4QzNjaWFGR25wRERQTUdBaHp3PT0="
kube-system, key-gate-prometheus, ServiceAccount (v1) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/rbac.yaml
+ apiVersion: v1
+ kind: ServiceAccount
+ metadata:
+   name: key-gate-prometheus
+   labels:
+     app.kubernetes.io/name: key-gate-prometheus
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-prometheus
+     app.kubernetes.io/managed-by: Tiller
+     app.kubernetes.io/version: "4.8.0.Final"
kube-system, key-gate-prometheus, Service (v1) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/service.yaml
+ apiVersion: v1
+ kind: Service
+ metadata:
+   name: key-gate-prometheus
+   labels:
+     app.kubernetes.io/name: key-gate-prometheus
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-prometheus
+     app.kubernetes.io/managed-by: Tiller
+ spec:
+   type: ClusterIP
+   ports:
+     - port: 80
+       targetPort: http
+       protocol: TCP
+       name: http
+   selector:
+     app.kubernetes.io/name: key-gate-prometheus
+     app.kubernetes.io/instance: key-gate-prometheus
kube-system, key-gate-prometheus, Deployment (apps) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/deployment.yaml
+ apiVersion: apps/v1
+ kind: Deployment
+ metadata:
+   name: key-gate-prometheus
+   labels:
+     app.kubernetes.io/name: key-gate-prometheus
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-prometheus
+     app.kubernetes.io/managed-by: Tiller
+     app.kubernetes.io/configuration-checksum: "34befa9d2ea39211432d54cf0663aa0736e43341b528be9d"
+     app.kubernetes.io/version: "4.8.0.Final"
+ spec:
+   replicas: 1
+   selector:
+     matchLabels:
+       app.kubernetes.io/name: key-gate-prometheus
+       app.kubernetes.io/instance: key-gate-prometheus
+   template:
+     metadata:
+       labels:
+         app.kubernetes.io/name: key-gate-prometheus
+         app.kubernetes.io/instance: key-gate-prometheus
+         app.kubernetes.io/version: "4.8.0.Final"
+       annotations:
+         checksum/config: "34befa9d2ea39211432d54cf0663aa0736e43341b528be9d"
+         prometheus.io/scrape: "true"
+         prometheus.io/path: "/oauth/metrics"
+         prometheus.io/port: "3000"
+     spec:
+       serviceAccountName: key-gate-prometheus
+       containers:
+         - name: keycloak-gatekeeper
+           image: "keycloak/keycloak-gatekeeper:5.0.0"
+           imagePullPolicy: IfNotPresent
+           args:
+             - --listen=0.0.0.0:3000
+             - --discovery-url=https://keycloak.eu-west-1.corp.holidayfox.ninja/auth/realms/master
+             - --client-id=$(CLIENT_ID)
+             - --client-secret=$(CLIENT_SECRET)
+             - --upstream-url=http://prometheus-operator-prometheus.monitoring.svc.cluster.local:9090
+             - --skip-upstream-tls-verify=true
+             - --enable-default-deny=true
+             - --enable-logging=false
+             - --enable-refresh-tokens=true
+             - --enable-session-cookies=false
+             - --enable-encrypted-token
+             - --encryption-key=$(ENCRYPTION_KEY)
+             - --resources=uri=/*|roles=user,prometheus|require-any-role=true
+             - --scopes="roles"
+             - --enable-metrics
+             - --enable-token-header=false
+             - --enable-authorization-header=false
+             - --enable-authorization-cookies=false
+           envFrom:
+             - secretRef:
+                 name: key-gate-prometheus
+                 optional: false
+           ports:
+             - name: http
+               containerPort: 3000
+               protocol: TCP
+           livenessProbe:
+             httpGet:
+               path: /oauth/health
+               port: http
+           readinessProbe:
+             httpGet:
+               path: /oauth/health
+               port: http
+           securityContext:
+             allowPrivilegeEscalation: false
+             readOnlyRootFilesystem: true
+             runAsNonRoot: true
+             runAsUser: 1000
+             runAsGroup: 1000
+           resources:
+             limits:
+               cpu: 100m
+               memory: 128Mi
+             requests:
+               cpu: 10m
+               memory: 10Mi
kube-system, key-gate-prometheus, Ingress (extensions) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/ingress.yaml
+ apiVersion: extensions/v1beta1
+ kind: Ingress
+ metadata:
+   name: key-gate-prometheus
+   labels:
+     app.kubernetes.io/name: key-gate-prometheus
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-prometheus
+     app.kubernetes.io/managed-by: Tiller
+   annotations:
+     external-dns.alpha.kubernetes.io/target: ingress.eu-west-1.corp.holidayfox.ninja
+     external-dns.alpha.kubernetes.io/ttl: "60"
+     forecastle.stakater.com/appName: Prometheus
+     forecastle.stakater.com/expose: "true"
+     kubernetes.io/ingress.class: nginx
+     kubernetes.io/tls-acme: "true"
+     nginx.ingress.kubernetes.io/proxy-buffer-size: 16k
+     
+ spec:
+   tls:
+     - hosts:
+         - "prometheus.eu-west-1.corp.holidayfox.ninja"
+       secretName: key-gate-prometheus-tls
+   rules:
+     - host: "prometheus.eu-west-1.corp.holidayfox.ninja"
+       http:
+         paths:
+           - path: /
+             backend:
+               serviceName: key-gate-prometheus
+               servicePort: http
identified at least one change, exiting with non-zero exit code (detailed-exitcode parameter enabled)

********************

        Release was not present in Helm.  Diff will show entire contents as new.

********************
kube-system, key-gate-kibana, Ingress (extensions) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/ingress.yaml
+ apiVersion: extensions/v1beta1
+ kind: Ingress
+ metadata:
+   name: key-gate-kibana
+   labels:
+     app.kubernetes.io/name: key-gate-kibana
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-kibana
+     app.kubernetes.io/managed-by: Tiller
+   annotations:
+     external-dns.alpha.kubernetes.io/target: ingress.eu-west-1.corp.holidayfox.ninja
+     external-dns.alpha.kubernetes.io/ttl: "60"
+     forecastle.stakater.com/appName: Kibana
+     forecastle.stakater.com/expose: "true"
+     kubernetes.io/ingress.class: nginx
+     kubernetes.io/tls-acme: "true"
+     nginx.ingress.kubernetes.io/app-root: /_plugin/kibana/app/kibana
+     nginx.ingress.kubernetes.io/proxy-buffer-size: 16k
+     
+ spec:
+   tls:
+     - hosts:
+         - "kibana.eu-west-1.corp.holidayfox.ninja"
+       secretName: key-gate-kibana-tls
+   rules:
+     - host: "kibana.eu-west-1.corp.holidayfox.ninja"
+       http:
+         paths:
+           - path: /
+             backend:
+               serviceName: key-gate-kibana
+               servicePort: http
kube-system, key-gate-kibana, Secret (v1) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/secrets.yaml
+ apiVersion: v1
+ kind: Secret
+ metadata:
+   name: key-gate-kibana
+   labels:
+     app.kubernetes.io/name: key-gate-kibana
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-kibana
+     app.kubernetes.io/managed-by: Tiller
+ data:
+   CLIENT_ID: "a3ViZXJuZXRlcw=="
+   CLIENT_SECRET: "QVFJQ0FIaFZNblRzb3Z0MEVlUk1qS2psTXdsT1hlVVp6SG9WNmQ1akxoR0JJREp0dEFFZFU2V3A4VDc0TkVabWMrdWE5bjkyQUFBQWd6Q0JnQVlKS29aSWh2Y05BUWNHb0hNd2NRSUJBREJzQmdrcWhraUc5dzBCQndFd0hnWUpZSVpJQVdVREJBRXVNQkVFREtPUDFDdE5pVXpVdDFwQVBBSUJFSUEvZVRyTnkrK1c5TEVlM0ZQZ2VyTFhVVDdlUmZ5NmhzZzRzd2hCamF6SHMweXRvOE0xR1ptbFpuVlZpSldtWVFscWx5NG83NEpqZDhkRjJGTHIwems1"
+   ENCRYPTION_KEY: "QVFJQ0FIaFZNblRzb3Z0MEVlUk1qS2psTXdsT1hlVVp6SG9WNmQ1akxoR0JJREp0dEFHUFhTUE0vVlJ2TUpmR29vN2g2Sjl3QUFBQWZqQjhCZ2txaGtpRzl3MEJCd2FnYnpCdEFnRUFNR2dHQ1NxR1NJYjNEUUVIQVRBZUJnbGdoa2dCWlFNRUFTNHdFUVFNVHFGL3pFdmdPNms3em1ubEFnRVFnRHU3TWJZb1JhcG9qaG9LSnBkT2Ixb3JXSG1wOWZyV2lCR1B2Y2syUVdlUU9yTzlUdWx5Tjh6M1lxcC9IbmQ4QzNjaWFGR25wRERQTUdBaHp3PT0="
kube-system, key-gate-kibana, ServiceAccount (v1) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/rbac.yaml
+ apiVersion: v1
+ kind: ServiceAccount
+ metadata:
+   name: key-gate-kibana
+   labels:
+     app.kubernetes.io/name: key-gate-kibana
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-kibana
+     app.kubernetes.io/managed-by: Tiller
+     app.kubernetes.io/version: "4.8.0.Final"
kube-system, key-gate-kibana, Service (v1) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/service.yaml
+ apiVersion: v1
+ kind: Service
+ metadata:
+   name: key-gate-kibana
+   labels:
+     app.kubernetes.io/name: key-gate-kibana
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-kibana
+     app.kubernetes.io/managed-by: Tiller
+ spec:
+   type: ClusterIP
+   ports:
+     - port: 80
+       targetPort: http
+       protocol: TCP
+       name: http
+   selector:
+     app.kubernetes.io/name: key-gate-kibana
+     app.kubernetes.io/instance: key-gate-kibana
kube-system, key-gate-kibana, Deployment (apps) has been added:
- 
+ # Source: keycloak-gatekeeper/templates/deployment.yaml
+ apiVersion: apps/v1
+ kind: Deployment
+ metadata:
+   name: key-gate-kibana
+   labels:
+     app.kubernetes.io/name: key-gate-kibana
+     helm.sh/chart: keycloak-gatekeeper-1.2.1
+     app.kubernetes.io/instance: key-gate-kibana
+     app.kubernetes.io/managed-by: Tiller
+     app.kubernetes.io/configuration-checksum: "80146e6bd4f4b77e47949c04cb6b8116d91ebf66441e8a6f"
+     app.kubernetes.io/version: "4.8.0.Final"
+ spec:
+   replicas: 1
+   selector:
+     matchLabels:
+       app.kubernetes.io/name: key-gate-kibana
+       app.kubernetes.io/instance: key-gate-kibana
+   template:
+     metadata:
+       labels:
+         app.kubernetes.io/name: key-gate-kibana
+         app.kubernetes.io/instance: key-gate-kibana
+         app.kubernetes.io/version: "4.8.0.Final"
+       annotations:
+         checksum/config: "80146e6bd4f4b77e47949c04cb6b8116d91ebf66441e8a6f"
+         prometheus.io/scrape: "true"
+         prometheus.io/path: "/oauth/metrics"
+         prometheus.io/port: "3000"
+     spec:
+       serviceAccountName: key-gate-kibana
+       containers:
+         - name: keycloak-gatekeeper
+           image: "keycloak/keycloak-gatekeeper:5.0.0"
+           imagePullPolicy: IfNotPresent
+           args:
+             - --listen=0.0.0.0:3000
+             - --discovery-url=https://keycloak.eu-west-1.corp.holidayfox.ninja/auth/realms/master
+             - --client-id=$(CLIENT_ID)
+             - --client-secret=$(CLIENT_SECRET)
+             - --upstream-url=https://vpc-cathex-corp-elasticsearch-jivhipclvo5dvcbjzrac7j42rm.eu-west-2.es.amazonaws.com/_plugin/kibana/
+             - --skip-upstream-tls-verify=false
+             - --enable-default-deny=true
+             - --enable-logging=false
+             - --enable-refresh-tokens=true
+             - --enable-session-cookies=false
+             - --enable-encrypted-token
+             - --encryption-key=$(ENCRYPTION_KEY)
+             - --resources=uri=/*|roles=user,kibana|require-any-role=true
+             - --scopes="roles"
+             - --enable-metrics
+             - --enable-token-header=false
+             - --enable-authorization-header=false
+             - --enable-authorization-cookies=false
+           envFrom:
+             - secretRef:
+                 name: key-gate-kibana
+                 optional: false
+           ports:
+             - name: http
+               containerPort: 3000
+               protocol: TCP
+           livenessProbe:
+             httpGet:
+               path: /oauth/health
+               port: http
+           readinessProbe:
+             httpGet:
+               path: /oauth/health
+               port: http
+           securityContext:
+             allowPrivilegeEscalation: false
+             readOnlyRootFilesystem: true
+             runAsNonRoot: true
+             runAsUser: 1000
+             runAsGroup: 1000
+           resources:
+             limits:
+               cpu: 100m
+               memory: 128Mi
+             requests:
+               cpu: 10m
+               memory: 10Mi
identified at least one change, exiting with non-zero exit code (detailed-exitcode parameter enabled)

Upgrading gabibbo97/keycloak-gatekeeper
Upgrading gabibbo97/keycloak-gatekeeper
Upgrading gabibbo97/keycloak-gatekeeper
Upgrading gabibbo97/keycloak-gatekeeper
Upgrading gabibbo97/keycloak-gatekeeper
Upgrading gabibbo97/keycloak-gatekeeper
Upgrading gabibbo97/keycloak-gatekeeper
Release "key-gate-alertmanager" does not exist. Installing it now.
NAME:   key-gate-alertmanager
LAST DEPLOYED: Mon Aug 12 08:28:36 2019
NAMESPACE: kube-system
STATUS: DEPLOYED

RESOURCES:
==> v1/Deployment
NAME                   READY  UP-TO-DATE  AVAILABLE  AGE
key-gate-alertmanager  0/1    1           0          3s

==> v1/Pod(related)
NAME                                    READY  STATUS             RESTARTS  AGE
key-gate-alertmanager-6dbd485f85-z5k8q  0/1    ContainerCreating  0         3s

==> v1/Secret
NAME                   TYPE    DATA  AGE
key-gate-alertmanager  Opaque  3     3s

==> v1/Service
NAME                   TYPE       CLUSTER-IP     EXTERNAL-IP  PORT(S)  AGE
key-gate-alertmanager  ClusterIP  100.65.134.31  <none>       80/TCP   3s

==> v1/ServiceAccount
NAME                   SECRETS  AGE
key-gate-alertmanager  1        3s

==> v1beta1/Ingress
NAME                   HOSTS                                         ADDRESS  PORTS  AGE
key-gate-alertmanager  alertmanager.eu-west-1.corp.holidayfox.ninja  80, 443  3s


NOTES:
To setup inside keycloak

  1) Create client in Keycloak with protocol 'openid-connect' and access-type: 'confidential'
  2) Add a redirect URL to https://alertmanager.eu-west-1.corp.holidayfox.ninja/oauth/callback
  3) Get the client ID and secret

Accessing logs

  kubectl -n kube-system logs deployments/key-gate-alertmanager


