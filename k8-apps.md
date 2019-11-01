
## Codefresh Build Configs

| Name        | Value           | 
| ------------- |:-------------:| 
| BUILD_HARNESS_VERSION      | 0.23.0 |
| CF_DOCKER_REPO_URL      | r.cfcr.io/cathex      |   
| HELM_VERSION | 2.14.1-r0      |    
| KUBE_CONTEXT | eu-west-2-corp-cathex-io      |   

## Docker Config

| Name        | Value           | 
| ------------- |:-------------:| 
| CF_DOCKER_REPO_URL      | r.cfcr.io/cathex |
| IMAGE_PULL_SECRET_REGISTRY      | r.cfcr.io      |   
| IMAGE_PULL_SECRET_PASSWORD | ***** |
| IMAGE_PULL_SECRET_USERNAME | ***** | 
| GIT_TOKEN | **|
| GIT_USERNAME | ** |
| GITHUB_TOKEN | ** |
| SLACK_CHANNEL | ** |
| SLACK_WEBHOOK_URL | ** |

## Prod Live Example Config

| Name        | Value           | 
| ------------- |:-------------:| 
| BASE_HOST      | cathex.ninja |
| NGINX_INGRESS_CLASS      | r.cfcr.io/cathex      |   
| NGINX_INGRESS_HOSTNAME | ingress.eu-west-2.cathex.ninja      |    
| KUBE_CONTEXT | eu-west-2-corp-cathex-io      |   

```yaml
environments:
  default:
    values:
      - ../environments/default.yaml.gotmpl

  staging:
    values:
      - ../environments/staging.yaml.gotmpl

  prod:
    values:
      - ../environments/prod.yaml.gotmpl

  unlimited:
    values:
      - ../environments/unlimited.yaml.gotmpl

  master:
    values:
      - ../environments/master.yaml.gotmpl

#
# Helm Defaults
#
helmDefaults:
  wait: true
  verify: false
  timeout: 600
  recreatePods: false
  force: true

repositories:
  # Cloud Posse incubator repo of helm charts
  - name: "cloudposse-incubator"
    url: "https://charts.cloudposse.com/incubator/"
#
# Kubernetes cluster
#
context: '{{ requiredEnv "KUBE_CONTEXT" }}'

releases:
  #
  # References:
  #   - https://github.com/cloudposse/charts/blob/master/incubator/monochart
  #
  - name: '{{ requiredEnv "RELEASE_NAME" }}'
    labels:
      color: "{{ requiredEnv "COLOR" }}"
      pull-request: "true"
    chart: "cloudposse-incubator/monochart"
    version: "0.11.0"
    wait: true
    force: true
    recreatePods: false
    hooks:
      - events: ["cleanup"]
        command: "/bin/sh"
        args: ["-c", 'kubectl annotate --overwrite namespace {{ requiredEnv "NAMESPACE" }} iam.amazonaws.com/permitted=.*']
    values:
      - fullnameOverride: "myapp-{{ requiredEnv "COLOR" }}"
        image:
          repository: '{{ env "IMAGE_NAME" | default "r.cfcr.io/cathex/myapp" }}'
          tag: '{{ env "IMAGE_TAG" | default "0.1.0" }}'
          pullPolicy: Always
          pullSecrets:
            - "{{ requiredEnv "RELEASE_NAME" }}-pull-secret-dockercfg "
        replicaCount: 1

        # Deployment configuration
        deployment:
          enabled: true
          pod:
            labels:
              logformat: "logfmt"
            annotations:
              iam.amazonaws.com/role: {{ .Environment.Values.ssm_iam_role_prefix }}{{ requiredEnv "CF_REPO_NAME"}}{{ .Environment.Values.ssm_iam_role_suffix }}
          strategy:
            type: "RollingUpdate"
            rollingUpdate:
              maxUnavailable: 1
          revisionHistoryLimit: 5

        # Trigger job that runs db-migrations.sh
        job:
          migrations:
            enabled: {{ .Environment.Values.db_migrations }}
            activeDeadlineSeconds: 300
            restartPolicy: "Never"
            annotations:
              "helm.sh/hook": "post-install, post-upgrade"
              "helm.sh/hook-delete-policy": "before-hook-creation"
            pod:
              args: ['/myapp/db-migrations.sh']

        # Configuration Settings
        configMaps:
          default:
            enabled: true
            env:
              DATABASE_URL: 'postgres://{{ requiredEnv "POSTGRESQL_USER" }}:{{ requiredEnv "POSTGRESQL_PASS" }}@{{ requiredEnv "POSTGRESQL_HOST" }}/{{ requiredEnv "POSTGRESQL_DBNAME" }}'
              APP_NAME: 'myapp'
              DEPLOYMENT: 'development'
              APP_ENV: 'development'
              TZ: 'UTC'
              RAISE_ERRORS: 'true'
              FORCE_SSL: 'false'
              TIMEOUT: 'false'
              PRETTY_JSON: 'true'
# Keeping chamber in SSM yet, because Amazon increased limits for GET API for Parameter Store up to 1000 requests/sec (previously was 40 requests/sec)
#              CHAMBER_SECRET_BACKEND: "S3"
#              CHAMBER_S3_BUCKET: {{ .Environment.Values.chamber_bucket }}

        # Service endpoint
        service:
          enabled: true
          type: ClusterIP
          ports:
            default:
              internal: 5000
              external: 80

        ingress:
          default:
            enabled: true
            {{- if .Environment.Values.oidc_ingress }}
            labels:
              dns: "route53"
            annotations:
              kubernetes.io/ingress.class: '{{ env "OIDC_INGRESS_NGINX_CLASS" | default "oidc-ingress" }}'
              kubernetes.io/tls-acme: "false"
              forecastle.stakater.com/expose: "true"
              forecastle.stakater.com/group: '{{ env "PORTAL_GROUP" | default "Myapp" }}'
              forecastle.stakater.com/appName: '{{ env "RELEASE_NAME" | default "service-dev-00" }}'
              forecastle.stakater.com/instance: '{{ env "OIDC_INGRESS_NGINX_CLASS" | default "oidc-ingress" }}'
            hosts:
              '{{ .Environment.Values.app_base_host }}': /
            tls:
              - hosts: ['{{ .Environment.Values.app_base_host }}']
            {{- else }}
            labels:
              dns: "route53"
            annotations:
              kubernetes.io/ingress.class: nginx
              kubernetes.io/tls-acme: "false"
              external-dns.alpha.kubernetes.io/target: '{{ requiredEnv "NGINX_INGRESS_HOSTNAME" }}'
              external-dns.alpha.kubernetes.io/ttl: "60"
            hosts:
              '{{ .Environment.Values.app_base_host }}': /
            {{- end }}
        probes:
          # Probe that ensures service is healthy
          livenessProbe:
            httpGet:
              path: /health
              port: 5000
            periodSeconds: 10
            initialDelaySeconds: 15
            timeoutSeconds: 3

          # Probe that ensures service has started
          readinessProbe:
            httpGet:
              path: /health/ready
              port: 5000
            periodSeconds: 10
            initialDelaySeconds: 15
            timeoutSeconds: 3

        resources:
          requests:
            memory: 50Mi
            cpu: 100m
          limits:
            memory: 200Mi
            cpu: 200m
```

## Example Of Codefresh Configs

| Name        | Value           | 
| ------------- |:-------------:| 
| BASE_HOST      | eu-west-2.prod.cathex.io |
| NGINX_INGRESS_CLASS      | nginx      |  
| NGINX_INGRESS_HOSTNAME | ingress.eu-west-2.prod.cathex.io      |   

```shell
export NGINX_INGRESS_HOSTNAME=ingress.eu-west-2.staging.cathex.io
export NGINX_INGRESS_KIND=DaemonSet
# email address shown on nginx error pages
export NGINX_INGRESS_SUPPORT_EMAIL=staging.system@checkatrade.com

# Specify the error codes here that Nginx Ingress in the Kubernetes cluster will intercept and provide the error pages for
# We want the app to provide custom error pages, so here we specify some codes that are not in use
# Use different codes for client and server (otherwise, Nginx will complain)
# https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/418
export NGINX_INGRESS_CUSTOM_CLIENTS_ERRORS=418
export NGINX_INGRESS_CUSTOM_SERVER_ERRORS=599
``` 

> git::https://github.com/cloudposse/helmfiles.git@releases/nginx-ingress.yaml?ref=0.47.0

```shell
export OIDC_INGRESS_INSTALLED=true

# OIDC_INGRESS_RULES is a semicolon separated list of rules to use
# in protecting the services behind the ingress. Unfortunately,
# the rules do not have access to the hostname, only the path part
# of the URL, so it is pretty much all or nothing.
# See https://github.com/gabibbo97/charts/tree/master/charts/keycloak-gatekeeper#fine-grained-rules-for-authentication
# and https://www.keycloak.org/docs/latest/securing_apps/index.html#example-usage-and-configuration
# for more information on configuring rules.
export OIDC_INGRESS_RULES="uri=/*|roles=qa"

# OIDC_INGRESS_HOST is the wildcard DNS name for everything protected by
# oidc-ingress
export OIDC_INGRESS_HOST="*.qa.cathex.io"

# OIDC_INGRESS_PORTAL_TITLE is the display name for the page
# listing all the services behind the OIDC ingress
export OIDC_INGRESS_PORTAL_TITLE="QA Portal"

# OIDC_INGRESS_PORTAL_TITLE is the DNS hostname for the page
# listing all the services behind the OIDC ingress
export OIDC_INGRESS_PORTAL_HOST="portal.qa.cathex.io"


# OIDC_INGRESS_NGINX_CLASS is the ingress class other ingresses
# will target to use this ingress
export OIDC_INGRESS_NGINX_CLASS=oidc-ingress

# OIDC_INGRESS_INGRESS_HOST is the hostname of the ingress
# IN FRONT OF (on the internet side of) oidc-ingress
export OIDC_INGRESS_INGRESS_HOST=${NGINX_INGRESS_HOSTNAME}
# OIDC_INGRESS_INGRESS_HOST is the hostname of
# the ingress BEHIND (protected by) oidc-ingress
export OIDC_INGRESS_NGINX_HOST=oidc-ingress-nginx-controller.oidc-ingress.svc

# Set OIDC_INGRESS_TLS_ENABLED to use TLS to access the
# oidc-ingress. Required to keep authentication cookies safe.
export OIDC_INGRESS_TLS_ENABLED=true

# Kind of deployment for ngingx. DaemonSet is recommended so that
# communication between nginx and services are all localhost.
export OIDC_INGRESS_NGINX_KIND=DaemonSet
# If using OIDC_INGRESS_NGINX_KIND=Deployment,
# OIDC_INGRESS_NGINX_REPLICA_COUNT sets the number of replicas to use.
# export OIDC_INGRESS_NGINX_REPLICA_COUNT=2

export OIDC_INGRESS_NGINX_METRICS_ENABLED=true
```

