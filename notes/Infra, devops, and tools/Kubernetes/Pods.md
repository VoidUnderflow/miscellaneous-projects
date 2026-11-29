Pod = smallest deployable unit of computing you can create and manage in k8s;
Pod = group of 1+ containers with shared storage and network resources + a spec for how to run the containers;

Generally, only tightly coupled containers should be in the same pod.
Can contain an `init container` that run during the startup.
Can inject an `ephemeral container` to debug a running pod.

Usually though, 1 container per pod.

Pods are usually not created directly, but through Deployments or Jobs.

`spec.os.name` -> `windows | linux`

Things I'll probably need to expand on:
- networking;
- security;
- resources: CPU / memory;

Static pods:
- bound to one Kubelet on a specific node;
- not managed by the control plane;

