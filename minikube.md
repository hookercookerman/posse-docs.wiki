## Starting 

```zsh
minikube start --memory=16384 --cpus=4 
```

```zsh
brew install kubernetes-helm.
```
## Cluster Role

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  annotations:
    rbac.authorization.kubernetes.io/autoupdate: "true"
  labels:
    kubernetes.io/bootstrapping: rbac-defaults
  name: cluster-admin
rules:
- apiGroups:
  - '*'
  resources:
  - '*'
  verbs:
  - '*'
- nonResourceURLs:
  - '*'
  verbs:
  - '*'
```

```zsh
kubectl create -f clusterrole.yaml
```

To create a ServiceAccount and associate it with the ClusterRole, use a ClusterRoleBinding, as below:

kubectl create serviceaccount -n kube-system tiller
kubectl create clusterrolebinding tiller-cluster-rule --clusterrole=cluster-admin --serviceaccount=kube-system:tiller
Initialize Helm as shown below:

helm init --service-account tiller
If you have previously initialized Helm, execute the following command to upgrade it:

helm init --upgrade --service-account tiller
Check if Tiller is correctly installed by checking the output of kubectl get pods as shown below:

kubectl --namespace kube-system get pods | grep tiller
  tiller-deploy-2885612843-xrj5m   1/1       Running   0   4d

## Helm Istio Install to Work locally 

```zsh
helm install install/kubernetes/helm/istio-init --name istio-init --namespace istio-system
helm install install/kubernetes/helm/istio --name istio --namespace istio-system
```