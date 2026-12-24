# Kubernetes

Used to scale docker containers (for 10-20 or more instances) and orchestrate it, which includes:

* Scheduling
* Networking for container communication
* Resilence operations (container down)
* Where to deploy the containers (Physically)
* Attach storage to the container

To do that, it interacts with the container engines behind the scenes (Docker).
The user will define via YAML file the description of the required orchestration (Manifest).
kubectl is CLI tool to interact with a Kubernetes.

## Kubernetes Architecture

![alt text](k8_arch.png)

Kubernetes is deployed in a cluster, which is formed by Nodes. Apart from that there are 
other important elements in the Kubernetes arch:

Control plane: manage all the nodes in a kubernetes cluster.
Node(s): Runs the kubelet (worker service) and the container engine.
Pod(s): A set of one or more containers. Is the samellest unit you can deploy. Pods are ephemeral and have a random ID.
Services: Resource for exposing network connectivity

### kubectl
Provides a CLI to interact/query with a kubernetes cluster.

`kubectl apply -f manifest.yaml` Start a deployment
`kubectl delete -f manifest.yaml` Delete a deployment

`kubectl get <object>` Check objects of a cluster
`kubectl get pods` Check pods of a cluster

`kubectl describe <object> <object name>` Check detailed a objects of a cluster
`kubectl describe service <service name>`

`kubectl scale deployment <deployment name> --replicas <# replicas>` : Scale a stateless app
`kubectl scale statefulset <deployment name> --replicas <# replicas>` : Scale a statefull app

`kubectl logs <pods name>`

### Manifests
A header plus two main parts: 
    * Define apiVersion and kind for metadata.
    * Metadata (essential info):
        * name and labels.
    * Spec:
        * defines the number of replicas.
        * a selector (for apply changes via kubectl).
        * template is used to create new pods.

The manifest are applied using `kubectl apply -f manifest.yaml`, which will trigger kubectl control plane scheduling to place the deployment into the nodes.

### Storage
For statefull applications, persistent volumens (PV) are used in kubernetes. Persistent volumen claims (PVC) are used to map PV to pods.

Storage class defines the details (latency/backup strat) of the PV.

It is defined in the spec section (volumeMounts and volumes) and in the PersistenVolumeClaim + Storage Class (applied with `kubectl apply -f`).

`kubectl get sc` : List storage classes
`kubectl get pvc`: List PVC's
`kubectl get pv` : List PV's

### Labels and selectors
Labels and selectors are used to identify resources

> Labels can be modified at any time, not selectors.

### Networking
Services are used to do networking on kubernetes clusters.
Load balancers are a build-in feature on Kubernetes.
Ingress rules are used to route traffic (HTTP/HTTPs) from outside to the services.


