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


