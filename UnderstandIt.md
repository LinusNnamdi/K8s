# Question:
How does k8s manifest(yaml script) interact with eachother on files in the same folder, file in a folder at it's level/ above it's level, images/container in ECR or any Other container registry.

# Answers:

Kubernetes manifests do not care about your local folder structure. They connect to each other inside the cluster using "metadata.labels" and "spec.selector" tags.
They pull container images directly from registries like AWS ECR or Docker Hub via the "image:". Check the code to see the usage.

### Tips:
1. Whether files are in the same folder, a subfolder, or a parent folder, kubectl reads them and matches "app: my-web" inside "web-app-ns".

2. The Service constantly scans "web-app-ns" for any Pod wearing the "app: my-web" sticker and automatically routes traffic to its IP even as Pods die and get recreated on different worker nodes.

3. The worker node's container runtime (containerd) reads the registry URL, downloads the image layers from AWS ECR or Docker Hub, and starts the container inside the Pod.

4. For public Docker Hub images, no login is needed. For private AWS ECR repositories, the worker node uses the credentials stored in "aws-ecr-cred" (or an AWS IAM Node Role on EKS) to authenticate before pulling.


# How to Apply Files Across Different Folder Levels

Because folders are just for organization, you have two ways to apply files across sibling or parent/child folders:

1. Apply recursively from the top folder (-R):

kubectl apply -R -f C:\MyApp\projects\k8s-project\
instead of doing it one by one like
kubectl apply -f C:\MyApp\k8s\filename.yaml

(The -R flag tells kubectl to scan all subfolders automatically.)

2. Use [kustomization.yaml] (The Production Way):
If you have files scattered above, beside, and below a folder, you can place a [kustomization.yaml] file in your root folder that explicitly lists relative paths to files at any level:

apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ./01-namespace.yaml
  - ./secrets/ecr-secret.yaml
  - ./app/deployment.yaml
  - ./app/service.yaml
  - ../shared-configs/common-configmap.yaml   # Even references a folder ABOVE!

Then you simply run [kubectl apply -k .] to deploy everything in the exact right order.