# General 

## Can I freely use these CDK recipes for my test or production environments? Can I modify them?

Yes.
The [Cloud Deployment Kit (CDK) for Spotfire®](https://github.com/spotfiresoftware/spotfire-cloud-deployment-kit) provides a reference and starting point for deploying Spotfire® using containers and Helm charts on a Kubernetes cluster. 

The Spotfire CDK repository contains recipes to build container images and Helm charts for certain Spotfire® products. These recipes provide a standard, canonical, typical or vanilla deployment for the Spotfire® Platform. They are suitable for most of the use case scenarios.

You are welcome to use, modify the recipes and adapt them to your specific use case, in compliance with the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). 

However, we recommend that you proceed by extending these container images and Helm charts, rather than modifying them:
- To extend the container images, create your recipes that use these official container images as base layer (using `FROM spotfire/<image-name>:<image-tag>`). This will make it easier for you to update your images when new official recipes are released.
- To extend the Helm charts, create charts that import the official charts. This way, it is easier for you to update your charts when new official recipes are released.

# Containers

## Why do you use the Debian base image for the Spotfire container recipes?

The main point of containerized applications is to provide just the application and the required dependencies. Most of the time, customers consume official images directly from the vendor, in whichever the base image distro the vendor provides. 

An astonishing majority of the official container images for different Cloud Native projects, in Docker hub and other container image registries, are using Debian and Ubuntu base images. 

As an example, Microsoft provides instructions for deploying .NET on several operating systems. However, Microsoft publishes the [.NET official container images](https://hub.docker.com/_/microsoft-dotnet-runtime) in Docker Hub only for Debian, Ubuntu and Alpine Linux distributions.
In a similar way, Spotfire provides installation packages and instructions for several OS. However, we publish container image recipes only for Debian.

Debian and Ubuntu distributions are stable, secure, and widely used for production.

## Where can I find the official pre-built Spotfire container images?

[Spotfire on Kubernetes®](https://spotfi.re/sok) is the set of official pre-built container images and Helm charts to deploy Spotfire on any [certified Kubernetes distribution ⧉](https://www.cncf.io/certification/software-conformance/). These images and charts are built using the recipes from the [Cloud Deployment Kit for Spotfire ⧉](https://github.com/spotfiresoftware/spotfire-cloud-deployment-kit), which is available on GitHub.

For details, see [Using pre-built Spotfire artifacts from the OCI Registry](https://docs.tibco.com/pub/sf-kbn/3.0.0/doc/html/user-guide/quick-start/spotfire-oci-registry.html).

**Note**: You are responsible for ensuring that your use of the container image complies with your license for the products contained in the image, including any limitations that prevent you from publishing the image for use by others, whether internally or externally.

## I have scanned the Spotfire containers images and I found several vulnerabilities. When are you going to address them?

The known CVEs (Common Vulnerabilities and Exposures) in a built container image might change over time as new vulnerabilities are discovered. 

Keep in mind that:
- OS distros generally do not fix ALL known CVEs, only the most critical or relevant ones at vendor's discretion.
- Different Software Composition Analysis (SCA) tools might differ on their reports and provide false positives.
- Some CVEs are not exploitable (with existence of publicly available examples).
- Some CVEs are not applicable due to the affected component is not accessible, not in use with the current configuration or not a dependency (not used at all).

For addressing the CVEs, there are two main cases:

1. If the vulnerabilities are from the software included in the container base image, those are normally addressed when the base image vendor releases new image updates or package updates from the respective software repositories (as with any operating system distro). New Debian images are released quite frequently, typically on a monthly basis, and latest available software packages are fetched from the official software repositories when building the images containers. In this case, you can just rebuild the container images. 
<br/><br/>If you inspect the Spotfire CDK container recipes, the `FROM `sentence in the `Dockerfile` for the Spotfire base image is pointing to the latest Debian image. Therefore, when you rebuild the images, you always use the latest published Debian base image. Note that it's crucial to rebuild without using cached layers. For instance, you can do this by running: `make DOCKER_CLI_BUILD_ARGS='--no-cache'`.
<br/><br/>You are also free to adapt the recipes to apply known fixes or use another modified container base image, a distroless image or build the image from scratch if you choose to. However, we recommend that you proceed by extending the provided images, rather than modifying them. This will make it much easier for you to update your images when new official recipes are released.

2. If the vulnerabilities are from the Spotfire software or the included dependencies in the Spotfire packages, those are normally addressed on new Spotfire releases or service packs (including upgraded third party software and product fixes), at discretion. For more information, see [Overview of Spotfire Releases](http://spotfi.re/lts).

In any case, you can rebuild your container images using the latest available base image, software dependencies, and the most recent Spotfire release.

Or, easier, you can fetch the latest Spotfire official images from the Spotfire registry, which are updated regularly. For more information, see [Spotfire on Kubernetes®](https://spotfi.re/sok). 

## Where can I find information about known security vulnerabilities?

Cloud Software Group has a dedicated product security and incident response team that proactively identifies vulnerabilities, implements strong security controls, drives [secure development practices,](https://www.citrix.com/content/dam/citrix/en_us/documents/about/cloud-software-group-secure-development-lifecycle-for-citrix-and-netscaler-products-and-services.pdf) and responds to product security incidents across the organization.

[The Cloud Software Group's trust center](https://www.cloud.com/trust-center) provides more information about Spotfire’s approach to security, privacy, and compliance. The Trust Center contains a section on [Vulnerability Response](https://www.cloud.com/trust-center/product-security/vulnerability-response).

Spotfire’s security advisories are published as knowledge base articles by support. A summary of all security advisories can be found in the [Spotfire community](https://community.spotfire.com/security-advisories/).

# Deployment platform & orchestration

## Can I deploy on AWS EKS / Azure AKS / Google GKE / Openshift / Canonical Charmed / Minikube / other ?

You can deploy the Cloud Deployment Kit for Spotfire on any working Kubernetes cluster from a [certified K8s distro](https://www.cncf.io/certification/software-conformance/).

See the [Cloud Deployment Kit for Spotfire® Prerequisites](https://github.com/spotfiresoftware/spotfire-cloud-deployment-kit#prerequisites) for information on the supported K8s versions.

There are dozens of different Kubernetes distributions (over 90 at the time of writing this). We have not validated each of them, we validate against certified K8s distro. If you find an issue when using the Cloud Deployment Kit for Spotfire on a certified K8s distro, you are welcome to [create an issue in the GitHub repository](https://github.com/spotfiresoftware/spotfire-cloud-deployment-kit/issues) or [contact Spotfire support](https://www.spotfire.com/support). 

## Why do you only describe deployment of Spotfire container images on Kubernetes?

The [CNCF landscape](https://landscape.cncf.io/) shows hundreds of tools focused on enhancing Kubernetes. Nowadays, Kubernetes is the clear orchestrator of choice for enterprises.

Kubernetes is predominant in the CNCF landscape, and it is endorsed by the major cloud service providers and many third party providers offering custom K8s certified distributions, installers, hosted Kubernetes, and as Kubernetes as a Service (KaaS).

## Why do you provide only Helm chart recipes for deployment on Kubernetes?

[Helm](https://helm.sh/) defines itself as the "package manager for Kubernetes".

Helm is a [CNCF](https://cncf.io/) Graduated project and it is a Linux Foundation project.

Helm is the overwhelming "package manager for Kubernetes" used by the user community and companies in platforms like [ArtifactHUB](https://artifacthub.io/) and in the major cloud service providers marketplaces.

## Is it possible to deploy the Spotfire container images on Kubernetes using kubectl / Operator Framework / other?

The [Cloud Deployment Kit for Spotfire®](https://github.com/spotfiresoftware/spotfire-cloud-deployment-kit) repository provides a reference and starting point for deploying [Spotfire®](https://www.spotfire.com/) using [containers](https://www.docker.com/resources/what-container) and [Helm charts](https://helm.sh/) on a [Kubernetes cluster](http://kubernetes.io/).

There are several other tools that you can use to deploy and orchestrate containers in Kubernetes. You can build the Spotfire container images using the provided container recipes. And you can deploy them on Kubernetes using any other application. However, you must manage the integration with that container platform by yourself.

We do not plan to provide recipes for orchestrating containers with other tools than Helm.

**Note**: We only validate the Spotfire containers deployment on Kubernetes, and only using the Spotfire Helm Charts.

## Is it possible to use the CDK for Spotfire with Portainer / Docker Swarm / Nomad / Mesos / other ?

The [Cloud Deployment Kit for Spotfire®](https://github.com/spotfiresoftware/spotfire-cloud-deployment-kit) repository provides a reference and starting point for deploying [Spotfire®](https://www.spotfire.com/) using [containers](https://www.docker.com/resources/what-container) and [Helm charts](https://helm.sh/) on a [Kubernetes cluster](http://kubernetes.io/).

You can build the Spotfire container images using the provided container recipes. And you can deploy them on any container platform of your choice that supports container images. However, you must manage the integration with that container platform by yourself.

We do not plan to provide recipes for orchestrating containers on other container platforms than Kubernetes.

**Note**: We only validate the Spotfire containers deployment on Kubernetes, and only using the Spotfire Helm Charts.

## Is it possible to use the CDK for Spotfire with Azure Container Instances / AWS Fargate / GCP CloudRun ?

See previous answer.