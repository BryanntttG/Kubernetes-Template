To ensure values get injected into yamls, cd into appropriate folder:
Example:

> cd API
> helm template .

Then to package after everything has been templated:

> helm package .

... This will generate a .tgz helm package

To release packge:
> helm install API API-<version#>.tgz 

If Errors were made:

> helm uninstall API

...Then remake package

To view the pod:

> kubectl get pods -n <namespace>



To view configmaps:

> kubectl get configmap -n <namespace>

To view secrets:
kubectl get secrets -n <namespace>




Other:

- Command to install NginX controller:
> kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.8.2/deploy/static/provider/cloud/deploy.yaml

- To view NginX pods:
> kubectl get pods -n ingress-nginx

To apply service.yaml:
> kubectl apply -f frontend/frontend-service.yaml

Get all services with the same namesapce:
> kubectl get services -n <namespace>