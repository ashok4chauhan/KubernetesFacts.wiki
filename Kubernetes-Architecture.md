Welcome to the KubernetesFacts wiki!

**Kubernetes Architecture**

Kubernetes architecture is a distributed system designed to automate the deployment, scaling, and management of containerized applications.

The architecture primarily consists of a Control Plane (often referred to as the master node) and multiple Worker Nodes.


<img width="518" height="319" alt="image" src="https://github.com/user-attachments/assets/2f45f8eb-9c6c-4356-9798-798cb1aef1c0" />




**Control Plane (Master Node)**
The Control Plane manages the worker nodes and the Pods running on them. It is responsible for maintaining the desired state of the cluster. Key components include:

  **kube-apiserver**: The front-end for the Kubernetes control plane, exposing the Kubernetes API. All communication between cluster components and external users goes through this API server.

  **etcd**: A consistent and highly available key-value store that stores all cluster data, including configuration data, state data, and metadata.

  **kube-scheduler**: Watches for newly created Pods with no assigned node and selects a node for them to run on, based on resource requirements, policy constraints, affinity, and anti-affinity specifications.
* kube-controller-manager: Runs controller processes that regulate the state of the cluster. Examples include:
* Node Controller: Responsible for noticing and responding when nodes go down.
* Replication Controller: Maintains the correct number of Pods for a replication controller object.
* Endpoints Controller: Populates the Endpoints object (which joins Services & Pods).
* Service Account & Token Controllers: Create default accounts and API access tokens for new namespaces.
* cloud-controller-manager (optional): Integrates Kubernetes with the underlying cloud provider's API. It manages cloud-specific control logic,        such as node controllers, route controllers, and service controllers.

**Worker Nodes**
Worker nodes are machines (physical or virtual) where the actual containerized applications run. Each worker node contains the following components:

**kubelet**: An agent that runs on each node in the cluster. It ensures that containers are running in a Pod and reports the status of the node and its Pods to the API server.

**kube-proxy**: A network proxy that runs on each node. It maintains network rules on nodes, allowing network communication to your Pods from inside or outside of the cluster.

**Container Runtime**: The software responsible for running containers (e.g., Docker, containerd, CRI-O). It pulls container images, starts and stops containers, and manages container resources.

This distributed design ensures high availability and scalability for your applications.