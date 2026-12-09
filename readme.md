# Complete CI/CD Pipeline with EKS and AWS ECR

An end-to-end CI/CD project that automates the deployment of a Java application to Kubernetes using Jenkins, Docker and AWS EKS.

The pipeline takes an application from a Git commit to running Kubernetes pods in approximately 30 seconds, without manual deployment steps. The project was developed through four iterations, exploring different Kubernetes providers and container registries.

## 🛠️ Technologies

| Category | Technologies |
|---|---|
| CI/CD | Jenkins, Jenkinsfile, Git |
| Cloud | AWS EKS, AWS ECR, Linode LKE |
| Containers | Docker |
| Orchestration | Kubernetes, kubectl |
| Build & Versioning | Java, Maven |
| Scripting | Groovy, Bash, envsubst |
| Security | Jenkins Credentials, AWS IAM |

## ✨ Features

- **Automated CI/CD pipeline:** Automatically triggers a Jenkins pipeline when changes are pushed to Git.
- **Automatic versioning:** Uses Maven to increment the application patch version.
- **Application build:** Builds the Java application into a JAR file.
- **Docker image creation:** Builds and tags Docker images with a version number and Jenkins build number.
- **Private image registry:** Pushes Docker images to Docker Hub or AWS ECR.
- **Automated deployment:** Deploys the application to AWS EKS using Kubernetes Deployment and Service manifests.
- **Deployment traceability:** Connects each deployed application version to its corresponding Jenkins build.
- **Automated release tracking:** Commits the updated application version back to Git.

## ⚙️ The Process

The project was developed in four iterations, gradually introducing more automation and improving the deployment process.

### 🔄 CI/CD Pipeline Overview

Every Git commit triggers a Jenkins pipeline consisting of five stages:

![CI/CD Architecture](images/ci-cd-architecture.png)

**Pipeline stages:**

1. **Increment Version:** Maven automatically increments the application patch version.
2. **Build Application:** Maven compiles the Java application and creates the JAR file.
3. **Build Docker Image:** Docker builds the application image and pushes it to the private container registry.
4. **Deploy to Kubernetes:** Jenkins updates the Kubernetes manifests with the new image tag and deploys the application to AWS EKS.
5. **Commit Version Update:** Jenkins commits the updated application version back to Git.

Docker images are tagged using the application version and Jenkins build number (e.g. `1.1.13-14`). This makes it possible to trace a running application back to its corresponding build.

AWS credentials, registry logins, Kubernetes configuration and Git access tokens are stored in the Jenkins Credentials Store.

---

### 🚀 Iteration 1 – Deploy to AWS EKS from Jenkins

The initial goal was to move Kubernetes deployments from manual execution to Jenkins.

- Configured Jenkins to connect to the AWS EKS cluster.
- Installed the required Kubernetes and AWS authentication tools.
- Added AWS credentials and Kubernetes configuration to Jenkins.
- Created a deployment stage in the Jenkins pipeline.

![Jenkins pipeline deployment](images/jenkins-pipeline-k8s.png)

_All pipeline stages completed, including the successful EKS deployment._

---

### 🌐 Iteration 2 – Deploy to Linode Kubernetes (LKE)

The second iteration explored deploying the application to another managed Kubernetes provider to understand portability and reduce cloud provider dependency.

- Created a managed Kubernetes cluster using Linode LKE.
- Replaced the initial manual kubeconfig setup with the Jenkins Kubernetes CLI plugin (`withKubeConfig`).
- Deployed a test NGINX application to the LKE cluster.
- Verified that the deployment process worked with a different Kubernetes provider.

![Linode LKE cluster](images/linode.png)

_The LKE cluster node is up and Ready._

![NGINX pod running on LKE](images/lke-pod-result.png)

_The NGINX pod running on the LKE cluster._

---

### 🐳 Iteration 3 – Full CI/CD Pipeline with Docker Hub

The third iteration introduced a complete automated CI/CD pipeline, connecting application builds, Docker image creation and Kubernetes deployments.

- Implemented all five Jenkins pipeline stages.
- Configured automatic application versioning using Maven.
- Created Kubernetes Deployment and Service manifests.
- Used `envsubst` to dynamically insert Docker image tags into Kubernetes manifests.
- Configured private Docker Hub authentication using Kubernetes `imagePullSecrets`.

![Jenkins CI/CD pipeline](images/complete-deployment-pipeline.png)

_All five stages completed: increment version, build app, build image, deploy and commit version update._

![Java application pods running on EKS](images/jave-maven%20pods%20running.png)

_The Java application pods created on EKS by the deployment stage._

---

### ☁️ Iteration 4 – Switch to AWS Elastic Container Registry (ECR)

The final iteration moved the container registry from Docker Hub to AWS ECR, keeping the images within the AWS environment.

- Created a private Amazon ECR repository.
- Updated the Jenkins pipeline to authenticate and push images to ECR.
- Configured a Kubernetes image pull secret for accessing the private ECR repository.
- Verified that the application could be deployed using images stored in ECR.
- Kept the existing pipeline stages unchanged.

![Jenkins pipeline with AWS ECR](images/pipeline-success.png)

_All five stages completed with ECR as the registry._

![AWS ECR repository](images/aws-ecr-image.png)

_The newly built image `1.1.13-14` in the private `java-maven-app` ECR repository._

![Java application pods running on EKS](images/pods-created.png)

_The Java application pods created on EKS using the image pulled from ECR._

## 📚 What I Learned

During this project, I gained practical experience with CI/CD automation, cloud infrastructure, containerization and Kubernetes deployments.

**Jenkins and CI/CD:**

- Building declarative Jenkins pipelines with multiple stages.
- Managing credentials and environment variables in Jenkins.
- Automating application builds, versioning and deployments.
- Troubleshooting pipeline failures using Jenkins console logs.

**Docker and Container Registries:**

- Building Docker images for Java applications.
- Tagging images using application versions and build numbers.
- Pushing and pulling images from private registries.
- Integrating Docker Hub and AWS ECR with Kubernetes.

**AWS and Kubernetes:**

- Deploying applications to managed Kubernetes clusters using AWS EKS.
- Configuring Kubernetes Deployments, Services and image pull secrets.
- Understanding how Jenkins authenticates and communicates with an EKS cluster.
- Using kubectl to inspect and troubleshoot Kubernetes resources.

**Automation and Integration:**

- Using Maven to automate application versioning.
- Working with Groovy and shell commands inside Jenkins pipelines.
- Using `envsubst` to dynamically configure Kubernetes manifests.
- Automating Git commits directly from Jenkins.
