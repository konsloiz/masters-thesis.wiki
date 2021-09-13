<img src="https://techblog.fexcofts.com/wp-content/uploads/2019/05/kubeflow.png" width="200"/>
<img src="https://raw.githubusercontent.com/kubeflow-kale/kale/master/docs/imgs/kale_logo.png" width="150"/>


# 1. Introduction: A high-level overview of Kubeflow

Kubeflow is the open-source machine learning toolkit for Kubernetes. The goal is to make scaling machine learning (ML) models and deploying them to production as simple as possible, by letting Kubernetes do what it’s great at: 

* Easy, repeatable, portable deployments on a diverse infrastructure (for example, experimenting on a laptop, then moving to an on-premises cluster or to the cloud)
* Deploying and managing loosely-coupled microservices
* Scaling based on demand

The following diagram shows Kubeflow as a platform for arranging the components of a ML system on top of Kubernetes:

![](https://i.ibb.co/JCdYS2p/image-2021-09-09-121115.png)

**ML Tools:** You can use whatever framework you are comfortable with.

Everything is built on top of Kubernetes so you can run the workflows across multiple environments.

# 2. A typical ML Workflow

![](https://i.imgur.com/FGJJr0G.png)

# 3. But first: Pipelines

**[Kubeflow Pipelines](https://www.kubeflow.org/docs/components/pipelines/overview/pipelines-overview/)** exists because Data Science and ML are inherently pipeline processes

Data science is inherently a pipeline workflow, from data preparation to training and deployment, every ML project is organized in these logical steps. Without enforcing a strict pipeline structure to Data Science projects, it is often too easy to create messy code, with complicated data and code dependencies and hard to reproduce results. Kubeflow Pipelines is an excellent tool to drive data scientists to adopt a disciplined (“pipelined”) mindset when developing ML code and scaling it up in the Cloud.

![](https://i.imgur.com/EKQwupW.png)

So, the Kubeflow Pipelines’ Python SDK is a great tool to automate the creation of these pipelines, especially when dealing with complex workflows and production environments.

**Benefits of running a Notebook as a Pipeline**

● The steps of the workflow are clearly defined

● Parallelization & isolation

   - Hyperparameter tuning

● Data versioning

● Different infrastructure requirements

   - Different hardware (GPU/CPU)

![](https://res.cloudinary.com/canonical/image/fetch/f_auto,q_auto,fl_sanitize,c_fill,w_720/https://lh6.googleusercontent.com/LJOpFT7GuN9g6lanWTxqU78M-FHGPXTTpMJD9Z2fHSfg0-NcqK3i0VyfnDIcFgcnmEG71jqCGNML_HwT1oHj0V_DlpkfhS9CeApbs-MkCCjkFATViqWFuXUBTZF8-05-1MBYtQp8)
![](https://res.cloudinary.com/canonical/image/fetch/f_auto,q_auto,fl_sanitize,c_fill,w_720/https://lh5.googleusercontent.com/hpAe-FJbhQKoHxtECGf4OI8eRAjPhPIApyaKKIDP8Fr-Jt--U-XUYBSsXHP9_yb9GpIUrwIB5RiSrWgpMkfKeeg6okMvi-pUaYbYGljyUYX7CHJHkNTpMEdi1oInk2YkuX1-ajcn)
![](https://miro.medium.com/max/2000/1*bncoqsrhRttoda6cL3eAgQ.jpeg)




**BUT!**

ML researchers or Data Scientists that don’t have strong software engineering expertise, so KFP can be perceived as **too complex and hard to use**. Data Science is often a matter of prototyping new ideas, exploring new data and models, experimenting fast and iteratively. Usually, the experimentation phase often happens directly in Jupyter Notebooks, where a Data Scientist exploits the power of interactivity and visualizations of Jupyter. Then, refactoring a messy Notebook to an organized KFP pipeline can be a challenging and time-consuming task.

**SO WHAT CAN WE DO?**

# 4. KALE

**Translating a Jupyter Notebook directly into a KFP**

The main idea behind Kale is to exploit the JSON structure of Notebooks to annotate them, both at the Notebook level (Notebook metadata) and at the single Cell level (Cell metadata). These annotations allow to:

* Assign code cells to specific pipeline components
* Merge together multiple cells into a single pipeline component
* Define the (execution) dependencies between them

Kale takes as input the annotated Jupyter Notebook and generates a standalone Python script that defines the KFP pipeline

![](https://miro.medium.com/max/2400/1*VG19kKPrKLa2vbnPIZva9g.png)

**Kale JupyterLab extension:** The extension provides a convenient Kubeflow specific left panel, where the user can set pipeline metadata and assign the Notebook’s cells to specific pipeline steps, as well as defining dependencies and merge multiple cells together. In this way, a Data Scientist can go from prototyping on a local laptop to a Kubeflow Pipelines workflow without ever interacting with the command line or additional SDKs.

![](https://miro.medium.com/max/2400/1*dLmr4D5WMiM8E3S7mt1r7Q.png)
![](https://miro.medium.com/max/2400/1*1Hzy8Z2iwa4Eld13qp-hnw.png)

**Main Challenges**

1. Kubeflow is complex - but we need Kubeflow Pipelines. What can we do?

   KFP is available as a standalone deployment: [Instructions to deploy Kubeflow Pipelines standalone to a cluster](https://www.kubeflow.org/docs/components/pipelines/installation/standalone-deployment/) - Kudos to Jan for the idea

2. KALE is published on [GitHub](https://github.com/kubeflow-kale/kale), so theoretically it can be installed on JupyterHub BUT: How can it be "connected" to the KFPs? 

   Run JupyterHub and KFP on the same cluster - Kudos to Jan for the idea

3. **MAIN challenge:** Arrikto suggests/distributes Kale in a bundle called [MiniKF](https://www.kubeflow.org/docs/distributions/minikf/minikf-gcp/) which includes:

   * Kubernetes (using Minikube)
   * Kubeflow
   * Kale, a tool to convert general-purpose Jupyter Notebooks to Kubeflow Pipelines workflows (GitHub)
   * Arrikto’s Rok, a data management software for data versioning and reproducibility  <--- this is licensed

_**  Can we install/use Kale without using Rok?**_ <--- under investigation

# 5. A high-level model of the approach

![](https://i.imgur.com/cxmNzW0.png)

***

_Disclaimer: Original idea, including information and figures is based on: [From Notebook to Kubeflow Pipelines to KFServing: the Data Science Odyssey - Karl Weinmeister, Google & Stefano Fioravanzo, Arrikto](https://kccncna20.sched.com/event/ekFQ)_ & _[Automating Jupyter Notebook Deployments to Kubeflow Pipelines with Kale - Stefano Fioravanzo](https://medium.com/kubeflow/automating-jupyter-notebook-deployments-to-kubeflow-pipelines-with-kale-a4ede38bea1f)_
