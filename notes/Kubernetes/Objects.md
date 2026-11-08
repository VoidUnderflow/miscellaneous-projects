Objects are persistent entities, which represent the state of the cluster.

You describe what you want through an object (`.yaml` file), k8s makes sure that the object exists.

They can describe:
- containerised apps;
- resources available to said apps;
- policies around how the apps behave (restarts, upgrades, fault-tolerance, etc.);

Objects can be manipulated through the API - either directly or indirectly (`kubectl`).
https://github.com/kubernetes/community/blob/main/contributors/devel/sig-architecture/api-conventions.md

All objects have a SPEC (desired state) and STATUS (current state).

Objects must set the following fields:
- `apiVersion`: version of k8s API used to create the object;
- `kind`: type of object to create;
- `metadata`: data that *helps* (??) uniquely identify the object: `name`, `UID`, `namespace` (optional)
- `spec`: object's desired state; what it must contain depends on the object;

`kubectl --validate`


