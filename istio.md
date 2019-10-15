## Why Istio

* Routing And Load Balancing
* Service Discovery
* Timeouts and Retries
* Policy enforcement
* Mointoring and Tracking 

## Config For Egress and AWS services

https://polothy.github.io/post/2018-11-07-istio-egress-dynamodb/

```shell
Egress to metadata server
Since we are using IAM to authenticate, the AWS SDK will send a request to 169.254.169.254 which is the metadata server. Envoy will block this, we unblock it with some good old YAML:

apiVersion: networking.istio.io/v1alpha3
kind: ServiceEntry
metadata:
  name: aws-metadata-service-entry
spec:
  hosts:
  - 169.254.169.254
  ports:
  - number: 80
    name: http
    protocol: HTTP
  resolution: DNS
  location: MESH_EXTERNAL
```

```shell
Egress to IAM service
Again, since we are using IAM for authentication, the AWS SDK will also send a request to sts.amazonaws.com which is the IAM Service. Let’s allow this request too. Note, this time it is HTTPS so we also need a VirtualService:

apiVersion: networking.istio.io/v1alpha3
kind: ServiceEntry
metadata:
  name: aws-sts-service-entry
spec:
  hosts:
  - sts.amazonaws.com
  ports:
  - number: 443
    name: https
    protocol: HTTPS
  resolution: DNS
  location: MESH_EXTERNAL
---
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: aws-sts-virtual-service
spec:
  hosts:
  - sts.amazonaws.com
  tls:
  - match:
    - port: 443
      sni_hosts:
      - sts.amazonaws.com
    route:
    - destination:
        host: sts.amazonaws.com
        port:
          number: 443
      weight: 100
```
```shell
Egress to DynamoDB
Finally, what we actually want to do, interact with DynamoDB. Allow this request with the following (modify AWS region as necessary):

apiVersion: networking.istio.io/v1alpha3
kind: ServiceEntry
metadata:
  name: dynamodb-service-entry
spec:
  hosts:
  - dynamodb.us-east-1.amazonaws.com
  ports:
  - number: 443
    name: https
    protocol: HTTPS
  resolution: DNS
  location: MESH_EXTERNAL
---
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: aws-dynamodb-virtual-service
spec:
  hosts:
  - dynamodb.us-east-1.amazonaws.com
  tls:
  - match:
    - port: 443
      sni_hosts:
      - dynamodb.us-east-1.amazonaws.com
    route:
    - destination:
        host: dynamodb.us-east-1.amazonaws.com
        port:
          number: 443
      weight: 100
```