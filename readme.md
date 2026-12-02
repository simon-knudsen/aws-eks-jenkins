# From Commit to Kubernetes: CI/CD for a Java App with Jenkins, EKS and LKE

**A pipeline that takes a Java application from a Git commit to running pods on managed Kubernetes in about 30 seconds, with no manual steps. I built it in four iterations across AWS and Linode.**

## Overview

Many teams still deploy by hand. Someone builds the app, picks an image tag and runs `kubectl` from their own laptop. That person becomes a bottleneck, there is no record of what was deployed, and when something breaks nobody can say which build is running in production.

This project replaces that process with an automated, traceable pipeline. Each of the four iterations solves one part of the problem: deploying from Jenkins, proving the approach works on a second cloud provider, automating versioning and releases, and moving the image registry into AWS.

## How it works

Every commit runs a Jenkins declarative pipeline with five stages:

1. **Increment version:** Maven raises the patch version (`build-helper:parse-version`, `versions:set`).
2. **Build app:** Maven builds the Java JAR.
3. **Build image:** Docker builds the image and pushes it to a private registry (Docker Hub, later AWS ECR).
4. **Deploy:** `envsubst` fills the image tag into the Kubernetes Deployment and Service manifests, and `kubectl` applies them to EKS (2 replicas, port 80 → 8080).
5. **Commit version bump:** Jenkins pushes the new version back to Git, so the code always matches what is deployed.

Images are tagged `<version>-<BUILD_NUMBER>` (e.g. `1.1.13-14`), so every running pod traces back to an exact Jenkins build. AWS keys, registry logins, the kubeconfig and the Git token are kept in the Jenkins credentials store and only given to the stages that need them.

![Project overview](images/ecr-pipeline.png)
_The final pipeline: Jenkins builds the image, pushes it to AWS ECR and deploys it to EKS._

## Tech stack

| Area | Tools and what I did |
| --- | --- |
| **CI/CD** | Jenkins multibranch declarative pipeline with separate version, build, image, deploy and release stages |
| **Containers** | Docker; versioned images pushed to private registries (Docker Hub and AWS ECR) |
| **Kubernetes** | Deployment and Service manifests, `imagePullSecrets` for private registries, `kubectl`, `envsubst` templating |
| **Cloud** | AWS EKS, AWS ECR, IAM-based cluster authentication; Linode LKE as a second provider |
| **Build & release** | Java, Maven, automatic semantic versioning, Git commits made by the pipeline |
| **Security** | Secrets in the Jenkins credentials store, scoped to individual stages |

## Results

- **About 30 seconds from commit to running pods**, with no manual steps.
- **Every running pod traces back to its build** through the version and build-number image tag.
- **Works on two cloud providers:** the same deploy pattern runs on AWS EKS and Linode LKE.
- **Changing registry was a configuration change, not a rewrite:** moving from Docker Hub to ECR changed the registry variables, credentials and pull secret, but none of the pipeline stages.
- **No secrets in the code**, and every deployment is logged in Jenkins.

## Project iterations

The `master` branch contains the starter application. The pipeline code for each iteration is on its own branch.

### 1. Deploy to EKS from Jenkins ([`deploy-on-k8s`](../../tree/deploy-on-k8s))

**Goal:** move deployments off an engineer's laptop and into the pipeline, without spreading cluster admin access.

- Installed `kubectl` and `aws-iam-authenticator` on the Jenkins server
- Added a kubeconfig for the EKS cluster and AWS credentials to Jenkins
- Extended the Jenkinsfile with a deploy stage that connects to EKS

![Jenkins pipeline stage view](images/jenkins-pipeline-k8s.png)
_All pipeline stages completed, including the deploy to EKS._

![Jenkins pipeline console output](images/pipeline-logs.png)
_Pipeline logs showing the deployment created on the EKS cluster._

### 2. Deploy to Linode LKE ([`deploy-to-lke`](../../tree/deploy-to-lke))

**Goal:** check whether the deploy process still works on a cheaper Kubernetes provider, to reduce vendor lock-in.

- Created a Kubernetes cluster on Linode LKE
- Replaced the manual server setup from iteration 1 with the Kubernetes CLI plugin (`withKubeConfig`), which loads the kubeconfig only for the deploy step
- Deployed a test nginx workload to the LKE cluster

![kubectl get node output](images/linode.png)
_The LKE cluster node is up and Ready._

![Jenkins pipeline stage view](images/deploy-to-lke.png)
_All pipeline stages completed, including the deploy to LKE._

![kubectl get pod output](images/lke-pod-result.png)
_The nginx pod running on the LKE cluster._

### 3. Full CI/CD with a private Docker Hub registry ([`jenkins-jobs`](../../tree/jenkins-jobs), earlier history)

**Goal:** make one commit produce one uniquely identified release, built, deployed and recorded with no manual steps.

- Built the full five-stage pipeline described in [How it works](#how-it-works)
- Wrote the Kubernetes Deployment and Service manifests, templated with `envsubst`
- Pulled images from a private Docker Hub repository using `imagePullSecrets`

![Project overview](images/Overview.png)
_Pipeline overview with Docker Hub as the registry._

![Jenkins pipeline stage view](images/complete-deployment-pipeline.png)
_All five stages completed: increment version, build app, build image, deploy and commit version update._

![kubectl get pod output](images/jave-maven%20pods%20running.png)
_The java-maven-app pods created on EKS by the deploy stage._

![kubectl describe pod output](images/image-build%20name.png)
_The pod runs the newly built image `simonknudsen7/demo-app:1.1.12-12` from Docker Hub._

### 4. Switch the registry to AWS ECR ([`jenkins-jobs`](../../tree/jenkins-jobs), latest)

**Goal:** keep production images inside the AWS account and under IAM, without rebuilding the pipeline.

- Created a private ECR repository
- Pointed the registry variables (`DOCKER_REPO_SERVER`, `DOCKER_REPO`) and Jenkins credentials at ECR
- Added a new cluster pull secret (`aws-registry-key`); the pipeline stages stayed the same

![Jenkins pipeline stage view](images/pipeline-success.png)
_All five stages completed with ECR as the registry._

![AWS ECR repository images](images/aws-ecr-image.png)
_The newly built image `1.1.13-14` in the private `java-maven-app` ECR repository._

![kubectl get pod output](images/pods-created.png)
_The java-maven-app pods created on EKS by the deploy stage._

![kubectl describe pod output](images/image%20url%20from%20ecr.png)
_The pod runs the image `java-maven-app:1.1.13-14` pulled from ECR._

## Key design decisions and trade-offs

| Decision | Why | Trade-off |
| --- | --- | --- |
| **EKS** instead of self-managed Kubernetes or ECS | AWS runs the control plane; standard Kubernetes carries over to other providers | Fixed hourly control-plane fee |
| **IAM authentication** (`aws-iam-authenticator`) | Cluster access is granted and revoked centrally in IAM | Uses long-lived AWS access keys for now |
| **Linode LKE** as a second provider | Lower-cost managed Kubernetes; tests portability | No equivalent to IAM or ECR, so access and registry are set up separately |
| **`withKubeConfig` plugin** instead of tools installed on the server | Nothing to install on Jenkins; kubeconfig only exists during the deploy step | One more plugin to keep updated |
| **`<version>-<BUILD_NUMBER>` tags** instead of `latest` | Every tag is unique and links to an exact build | The pipeline's own version-bump commit can trigger a build loop unless ignored |
| **`envsubst`** instead of Helm or Kustomize | Simplest tool that solves the templating problem | No release history or built-in rollback |
| **ECR** instead of Docker Hub | IAM-controlled, same region as the cluster, no pull rate limits | More AWS lock-in, the opposite of iteration 2; right for a team already committed to EKS |

## Challenges and lessons learned

- **Reading Jenkins logs.** Jenkins messages, shell commands, kubectl output and AWS errors all end up in one long log. I learned to go to the failed stage and look for lines starting with `+`, which show the exact command Jenkins ran; the error usually follows right after.
- **Letting Jenkins push to GitHub.** This was the hardest step. It needed a personal access token with write access stored as a Jenkins credential, a Git user name and email, and an explicit branch in the push (`git push origin HEAD:jenkins-jobs`), because Jenkins checks out a commit, not a branch.
- **Variables across Groovy, the shell and `envsubst`.** Groovy fills in variables inside double quotes, single-quoted commands go to the shell unchanged, and `envsubst` only sees exported variables. Getting the image name into the deployed manifest meant understanding all three layers.
- **Switching to ECR touched four places.** The image name needs the full registry address, `docker login` must target ECR, Jenkins needs new credentials, and the cluster needs a new pull secret. If any one is wrong, the push or the pod start fails.
- **Main takeaways:** on EKS, who can deploy is an IAM question; the CI server is infrastructure that has to be maintained; and putting settings like the registry in variables early is what made later changes cheap.

## Next steps: path to production

These iterations focus on a working end-to-end pipeline. To run it for a real team, I would close these gaps:

| Gap | Fix | Why it matters |
| --- | --- | --- |
| Long-lived AWS access keys | IAM roles for Jenkins, IRSA for workloads | Credentials that never expire are the biggest security risk here |
| Static ECR credential | `aws ecr get-login-password` at build time, or image pulls through the node IAM role | ECR tokens expire after 12 hours |
| `envsubst` has no rollback | Helm chart deployed through GitOps (e.g. Argo CD) | Release history, one-command rollback, cluster kept in sync with Git |
| Clusters and registry created by hand | Terraform for EKS/LKE and ECR | Environments can be reviewed, rebuilt and recreated per stage |
| Version-bump commit triggers a new build | Configure Jenkins to ignore `ci: version bump` commits | Prevents build loops and wasted CI time |
| Deploy tools installed on the Jenkins server | Run deploy steps in a container agent | Tool versions are pinned and recorded in code |
| Jenkins has cluster-admin access | Dedicated Kubernetes role limited to its namespace | Least privilege |
| Deployment has no health checks or limits | Readiness/liveness probes, CPU/memory requests and limits | Kubernetes can detect unhealthy pods and schedule sensibly |
| Images are not scanned | ECR image scanning and lifecycle policies | Catches known vulnerabilities and cleans up old images |
