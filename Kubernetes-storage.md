**Kubernetes storage**

Kubernetes storage provides mechanisms for applications running in containers to access and persist data, independent of the container's lifecycle.

Containers are inherently ephemeral; any data written inside a container is lost when the container restarts, crashes, or is deleted. Kubernetes addresses this by offering robust storage solutions that allow applications to store and retrieve data persistently.

**Key Concepts in Kubernetes Storage:**
1. **Volumes**:

   * The most fundamental unit of storage in Kubernetes.
   * A directory, potentially with some data in it, that is accessible to all containers in a Pod.
   * A Volume's lifecycle is tied to the Pod's lifecycle; it is created when the Pod is created and exists as long as the Pod exists. If the Pod restarts, the Volume's data persists. If the Pod is deleted, the Volume is also deleted (for most types).
   * Examples: emptyDir (temporary, shared storage within a Pod), hostPath (mounts a file or directory from the host node), configMap, secret, gitRepo (deprecated).
       1. **EmptyDir**: A Kubernetes volume is an ephemeral storage mechanism created when a Pod is assigned to a node, providing temporary, initially empty space that lasts only as long as that Pod runs. It is ideal for scratch space, caching, or sharing data between containers within the same pod, with data being deleted permanently when the pod is removed.The volume is created when the pod is assigned to a node and deleted when the pod is removed. Data survives container crashes and restarts.It is defined within the Pod specification and mounted by one or more containers in that Pod.Because it is ephemeral, it is not suitable for persistent data storage.

       2. **hostPath** : Mount a directory **/var/local/data** as a volume from the host machine to **/usr/share/nginx/html** location of a container pod.Any data written by the container at **/usr/share/nginx/html** location will be persisted at **/var/local/data** location of the host machine. If the pod terminates, data will remain safe at **/var/local/data** location.hostPath volume is not recommended for production-grade applications.hostPath volume only works fine in the single-node cluster. But not in the multi-node cluster. Because the pods under a deployment/replicaSet would use the /var/local/datadirectory on all the nodes and expect all nodes to contain the same data. But it is not possible, since they are different nodes.
 

2. **PersistentVolumes (PVs)**:

   * A piece of storage in the cluster that has been provisioned by an administrator or dynamically provisioned using StorageClasses.
   * It is a cluster-wide resource, independent of any specific Pod.
   * PVs represent the actual storage resource (e.g., a cloud provider's disk, an NFS share, iSCSI).
   * They define capacity, access modes, and reclaim policy.
   * A PV will be in one of the following phases:
      1. Available — a free resource that is not yet bound to a claim.
      1. Bound — the volume is bound to a claim.
      1. Released — the claim has been deleted, but the resource is not yet reclaimed.
      1. Failed — the volume has failed its automatic reclamation.

3. **PersistentVolumeClaims (PVCs)**:

   * A request for storage by a user.
   * A PVC consumes PV resources. Users specify the desired size, access modes (e.g., ReadWriteOnce, ReadOnlyMany, ReadWriteMany), and optionally a StorageClass. The accessMode must be matched between the PV and PVC.
   * Kubernetes attempts to find a matching PV for a PVC. If a suitable PV exists, it is "bound" to the PVC.

    persistentVolumeReclaimPolicy —

      1. Retain — volume will be retained, after associate pod terminates.
      1. Delete — volume will be deleted after associate pod terminates.
      1. Recycle — volume will be recycled for future use.

4. **StorageClasses**:

   * An abstraction layer that allows administrators to describe "classes" of storage.
   * They define the provisioner (e.g., AWS EBS, Google Persistent Disk, Azure Disk, NFS), parameters (e.g., disk type, IOPS), and reclaim policy for dynamically provisioned PVs.
   * When a PVC requests a StorageClass, Kubernetes can dynamically provision a new PV that matches the PVC's requirements, eliminating the need for manual PV creation.
    *  volumeBindingMode:
        1. Immediate — Immediately provisions PV after PVC is created.
        1. WaitForFirstConsumer— will delay the provisioning of a PV until a Pod using the PVC is created.

5. **Access Modes**:

   * Define how the storage can be mounted by Pods:
   * ReadWriteOnce (RWO): The volume can be mounted as read-write by a single node.
   * ReadOnlyMany (ROX): The volume can be mounted as read-only by many nodes.
   * ReadWriteMany (RWX): The volume can be mounted as read-write by many nodes. (Support for this depends on the specific storage provider).

6. **Reclaim Policy**:

   * Determines what happens to a PV when its bound PVC is deleted:
   * Retain: The PV remains, and its data is preserved. An administrator must manually reclaim it.
   * Delete: The PV and the underlying storage asset are automatically deleted.
   * Recycle: (Deprecated) The volume is wiped and made available for a new claim.

This layered approach allows developers to request storage without needing to know the underlying infrastructure details, while administrators can manage and provision storage resources effectively.