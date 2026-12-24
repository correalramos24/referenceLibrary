# Deploy a stateless application

Stateless application: Don't save any internal state of context.

1. Create a manifest.yaml file. => This create a deployment
    * Define apiVersion and kind for metadata
    * spec defines the number of replicas, a selector and the template
    * template is used to create new pods
2. Deploy the manifest via kubectl
3. Scalation & monitoring:
    Applications needs to be designed to scale and react to demand (scale up & down).
    `kubectl scale deployment <deployment name> --replicas <# replicas>`
    `kubectl get <object>` is the easy way for monitoring a kubernetes cluster

## Deply a statefull application

Statefull application: Save some internal state (DB backends)

1. Create a manifest file => This create a deployment
    * Kind: StatefulSet
2. Deploy the manifest via kubectl
    * Pods are create, this time, one after the other, not all at once.