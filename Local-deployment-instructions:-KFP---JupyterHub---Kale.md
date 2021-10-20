## 1. Deploy Kubeflow Pipelines:

`kubectl apply -k github.com/kubeflow/pipelines/manifests/kustomize/cluster-scoped-resources?ref=1.7.0`

`kubectl wait --for condition=established --timeout=60s crd/applications.app.k8s.io`

`kubectl apply -k github.com/kubeflow/pipelines/manifests/kustomize/env/dev?ref=1.7.0`

`kubectl port-forward -n kubeflow svc/ml-pipeline-ui 8080:80`

You can access the Kubeflow Pipelines UI at http://localhost:8080/

## 2. JupyterHub

Important! You need to use [this config.yaml](https://github.com/konsloiz/masters-thesis/blob/main/Helm/config.yaml)

`helm install jupyter jupyterhub/jupyterhub --version=v0.11.0 -f config.yaml -n kubeflow --timeout 180s`

`kubectl port-forward -n kubeflow svc/proxy-public 8888:80`

You can access the Kubeflow Pipelines UI at http://localhost:8888/

[This](https://github.com/konsloiz/masters-thesis/blob/main/Dockerfile/Dockerfile) is the custom JupyterHub docker image.

## 3. Some notebooks for testing

1. [Open-Vaccine](https://github.com/konsloiz/masters-thesis/blob/main/open-vaccine.ipynb)
2. [Titanic](https://github.com/konsloiz/masters-thesis/blob/main/titanic_dataset_ml.ipynb)

## 4. Serving

[From Notebook to Kubeflow Pipelines to KFServing](http://codelabs.arrikto.com/codelabs/minikf-kale-katib-kfserving/index.html?index=..%2F..index#5)
