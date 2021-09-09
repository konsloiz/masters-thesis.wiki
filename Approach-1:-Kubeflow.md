<img src="https://user-images.githubusercontent.com/5319646/37641015-10cb00f6-2c53-11e8-9195-65f2dbc60955.jpg" width="100"/>

# 1. Introduction: A high-level overview of Kubeflow

Kubeflow is the open-source machine learning toolkit for Kubernetes. The goal is to make scaling machine learning (ML) models and deploying them to production as simple as possible, by letting Kubernetes do what it’s great at: 

* Easy, repeatable, portable deployments on a diverse infrastructure (for example, experimenting on a laptop, then moving to an on-premises cluster or to the cloud)
* Deploying and managing loosely-coupled microservices
* Scaling based on demand

The following diagram shows Kubeflow as a platform for arranging the components of a ML system on top of Kubernetes:

![](https://i.ibb.co/JCdYS2p/image-2021-09-09-121115.png)

**ML Tools:** You can use whatever framework you are comfortable with.

Everything is built on top of Kubernetes so you can run the workflows across multiple environments.

