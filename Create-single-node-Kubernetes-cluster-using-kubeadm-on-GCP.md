## Create Virtual Private Cloud Network in Google Cloud Storage
In this section a dedicated Virtual Private Cloud (VPC) network will be setup to host the Kubernetes cluster. 

Create the k8s-demo custom VPC network: 

`gcloud compute networks create k8s-demo --subnet-mode custom`

A subnet must be provisioned with an IP address range large enough to assign a private IP address to each node in the Kubernetes cluster.

Create the kubernetes subnet in the k8s-demo VPC network:

`gcloud compute networks subnets create kubernetes \`
  `--network kubeadm-network \`
  `--range 10.240.0.0/24`

## References:
https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/
https://github.com/kelseyhightower/kubernetes-the-hard-way
https://wiki.learnlinux.tv/index.php/How_to_build_your_own_Raspberry_Pi_Kubernetes_Cluster#Install_flannel_network_driver
https://phoenixnap.com/kb/install-kubernetes-on-ubuntu
