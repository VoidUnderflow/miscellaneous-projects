https://github.com/mmumshad/kubernetes-the-hard-way - configuring a Kubernetes cluster (sort of) manually.
### Ch. 04
#### Preamble
- Had to learn about: CAs, certificates, certificate chains, root CAs, TLS, openssl.
- CA is usually the cluster itself, with the root created when cluster is bootstrapped; it's usually just a certificate and a private key pair;
- with `kubeadm`, it lives on the control plane nodes;
- For managed clusters, the provider runs the CA so you don't get the private key(?).
- The following seemingly need TLS certificates: etcd, kube-apiserver, kube-controller-manager, kube-scheduler, kubelet, kube-proxy.

#### Generate a certificate manually
https://kubernetes.io/docs/tasks/administer-cluster/certificates/#openssl
`openssl genrsa -out ca.key 2048` -> generate an RSA private key, 2048 bits and save it as ca.key.

`openssl req -new -key ca.key -subj "/CN=KUBERNETES-CA/O=Kubernetes" -out ca.csr`:
- `req -new` = new certificate request;
- `-key ca.key` = use the key we've just generated;
- `-subj "/CN=KUBERNETES-CA/O=Kubernetes"`, CN = Common Name, O = Organisation;
- `-out ca.csr` = write the CSR here;

`openssl x509 -req -in ca.csr -signkey ca.key -out ca.crt -days 1000` -> generate X.509 certificate, input is the CSR we've generated, self-sign it, write it to ca.crt and give it a validity of 1000 days;

#### The admin certificate & key
Kubernetes has no user DB. When a client connects to the API server over TLS, it presents a certificate, and the server:
1. Checks the cert is signed by the CA it trusts (authentication)
2. Reads the identity out of the cert's subject: CN -> username, O -> group
3. Checks the username and group against the RBAC rules (Roles and RoleBindings stored in etcd) to decide what the client is allowed to do (authorization).

`CN=admin` => user `admin`
`O=system:masters` => the `system:masters` group, which is hardcoded as a superuser group that bypasses RBAC

#### The other certificates
**Each service is effectively a user.** You assume the role of admin then do things through kubectl. The other services that we created certificates for are also users and their groups have built-in RBAC roles (e.g: `system:kube-scheduler`)

Generating a server certificate for the API service is more complicated, as it requires an openssl config file that contains every address anyone uses to reach the API server, put into the cert's `subjectAltName` list. Same goes for etcd.

#### ServiceAccounts
The Kubernetes Controller Manager also needs a keypair to generate and sign service account tokens (see https://kubernetes.io/docs/reference/access-authn-authz/service-accounts-admin/).

- A `ServiceAccount` provides an identity for processes that run in a Pod. One such process can use the identity of its associated ServiceAcct to authenticate to the cluster's API server.
- Human users are cluster-wide, `ServiceAccounts` are namespaced.
- In RBAC, a `ServiceAccount` shows up as a username and you bind roles to it as for a human user.

When a pod is created, a token volume + a `volumeMount` at `/var/run/secrets/kubernetes.io/serviceaccount` are also created. It stores:
- a JWT obtain by the kubelet, bound to the Pod. expires when the Pod is deleted, has a default lifespan of 1hr; the kubelet can refresh it;
  this token is signed with the private key mentioned above;
- `ca.crt` so the Pod can verify the API server's cert;
- the namespace the Pod is in;

To revoke all tokens, you delete and re-create the ServiceAccount. This changes its UID - all old tokens reference the old one.

### Ch. 05
#### kubeconfig
= YAML file that tells a client which API server to talk to and what credentials to use;

Example kubeconfig, with multiple contexts:
```yaml
apiVersion: v1
kind: Config

clusters:
- name: prod
  cluster:
    server: https://prod.example.com:6443
    certificate-authority-data: LS0tLS1CRUdJTi...   # base64 of prod's ca.crt
- name: staging
  cluster:
    server: https://10.0.0.50:6443
    certificate-authority-data: LS0tLS1CRUdJTi...   # base64 of staging's ca.crt

users:
- name: me-admin
  user:
    client-certificate-data: LS0tLS1CRUdJTi...      # base64 of the cert
    client-key-data: LS0tLS1CRUdJTi...              # base64 of the key
- name: me-readonly
  user:
    client-certificate-data: LS0tLS1CRUdJTi...
    client-key-data: LS0tLS1CRUdJTi...

contexts:
- name: prod-readonly
  context:
    cluster: prod
    user: me-readonly
- name: staging-admin
  context:
    cluster: staging
    user: me-admin
    namespace: dev

current-context: staging-admin
```

Can switch between contexts with:
```bash
kubectl config use-context staging-admin
```

The course generates kubeconfigs for:
- `kube-proxy`
- `kube-controller-manager`
- `kube-scheduler`
- `admin` user

Example kubeconfig creation through kubectl:
```yaml
{
  kubectl config set-cluster kubernetes-the-hard-way \
    --certificate-authority=/var/lib/kubernetes/pki/ca.crt \
    --server=https://127.0.0.1:6443 \
    --kubeconfig=kube-scheduler.kubeconfig

  kubectl config set-credentials system:kube-scheduler \
    --client-certificate=/var/lib/kubernetes/pki/kube-scheduler.crt \
    --client-key=/var/lib/kubernetes/pki/kube-scheduler.key \
    --kubeconfig=kube-scheduler.kubeconfig

  kubectl config set-context default \
    --cluster=kubernetes-the-hard-way \
    --user=system:kube-scheduler \
    --kubeconfig=kube-scheduler.kubeconfig

  kubectl config use-context default --kubeconfig=kube-scheduler.kubeconfig
}
```

Gotchas:
- `kube-proxy` runs on worker nodes, so it needs to go through the load balancer (in case a control plane node dies);
- the user name in the kubeconfig is just a label; the real identity is on the cert (CN+O, see previous section);
- the `admin` kubeconfig is for `kubectl`, which we use;

### Ch. 06 - etcd encryption secrets
The content of `etcd` (cluster state, app configs, secrets) should probably be encrypted.

Example encryption config:
```yaml
kind: EncryptionConfig
apiVersion: v1
resources:
  - resources:
      - secrets          # which resource types to encrypt
    providers:           # how, in order
      - aescbc:
          keys:
            - name: key1
              secret: ${ENCRYPTION_KEY}
      - identity: {}
```

The API server tries the providers **in order** until one works.
`identity` = no encryption

In this tutorial, the key is stored in plain text on the same node as the API server. Production clusters usually use a `kms` provider instead.

### Ch. 07 - bootstrapping etcd
K8s components are stateless, so cluster state is stored in `etcd`. If you lose `etcd`, cluster's gone.

`etcd` is replicated - each control plane node runs an etcd member. A write only succeeds once a quorum of members agree.

This tutorial uses 2, usually you should use 3-5.

Two kinds of traffic:
- client traffic: RWs through the API server;
- peer traffic: etcd members replicating to each other

URLs:
- `--listen-*-urls`: the addresses etcd binds to on this machine;
- `--advertise-*-urls` / `--initial-advertise-peer-urls`: the addresses it tells others to use to reach it;

This chapter:
- downloads the `etcd` server and the `etcdctl` CLI;
- copies the etcd server cert and key into `/etc/etcd` + locks down their permissions;
- looks up the node IPs and writes the `systemd unit file` (small config file that tells systemd how to manage one thing - e.g: a service: what to run, when to start it, what to do when it dies)
```ini
[Unit]
Description=etcd
Documentation=https://github.com/coreos

[Service]
ExecStart=/usr/local/bin/etcd \
  --name controlplane01 \
  --cert-file=/etc/etcd/etcd-server.crt \
  ...
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```
- starts `etcd` on both control plane nodes;

### Ch. 08 
Configures the load balancer, API server, Scheduler, and Controller Manager. Systemd unit files for each of them + configures certs, encryption (for API server), etc.

### Ch. 09
Installs the Container Runtime Interface (CRI) on the worker nodes.
`containerd` replaced docker and it needs `CNI Plugins` to configure container networks + `runc` to do the job of running containers.

https://github.com/containerd/containerd/blob/main/docs/getting-started.md

### Ch. 10
Install `kubelet` and `kube-proxy` on the worker nodes.
Kubernetes uses "Node Authorizer" to specifically authorize API requests made by kubelets. Kubelets must use a credential that identifies them being in the `system:nodes` group, with a username of `system:node:<nodeName>`.

Example kubelet config:
```yaml
kind: KubeletConfiguration
apiVersion: kubelet.config.k8s.io/v1beta1
authentication:
  anonymous:
    enabled: false
  webhook:
    enabled: true
  x509:
    clientCAFile: /var/lib/kubernetes/pki/ca.crt
authorization:
  mode: Webhook
containerRuntimeEndpoint: unix:///var/run/containerd/containerd.sock
clusterDomain: cluster.local
clusterDNS:
  - ${CLUSTER_DNS}
cgroupDriver: systemd
resolvConf: /run/systemd/resolve/resolv.conf
runtimeRequestTimeout: "15m"
tlsCertFile: /var/lib/kubernetes/pki/${HOSTNAME}.crt
tlsPrivateKeyFile: /var/lib/kubernetes/pki/${HOSTNAME}.key
registerNode: true
```

Example kubelet systemd unit file:
```
[Unit]
Description=Kubernetes Kubelet
Documentation=https://github.com/kubernetes/kubernetes
After=containerd.service
Requires=containerd.service
[Service]
ExecStart=/usr/local/bin/kubelet \\
  --config=/var/lib/kubelet/kubelet-config.yaml \\
  --kubeconfig=/var/lib/kubelet/kubelet.kubeconfig \\
  --node-ip=${PRIMARY_IP} \\
  --v=2
Restart=on-failure
RestartSec=5
[Install]
WantedBy=multi-user.target
```

Similar config needed for kube-proxy.

### Ch. 11 - TLS bootstrapping
With TLS bootstrapping, the nodes can generate certificate key pairs by themselves, as well as CSRs, submitting the CSR to the Kubernetes CA (Certificates API(?)), retrieve signed cert, generate kube-config file, start and join the cluster.

Requesting a new certificate through CSR needs to be manually approved by a cluster admin.

Steps:
1. Create a bootstrap token to be used by kubelet. It will be associated with a group, in our case: `system:bootstrappers:worker`.
https://kubernetes.io/docs/reference/access-authn-authz/bootstrap-tokens/
2. Authorize kubelets to create CSR (you add the group we've just created to `system:node-bootstrapper`).
```bash
kubectl create clusterrolebinding create-csrs-for-bootstrapping \
  --clusterrole=system:node-bootstrapper \
  --group=system:bootstrappers \
  --kubeconfig admin.kubeconfig
```
3. Authorize kubelets to approve CSRs.
```bash
   kubectl create clusterrolebinding auto-approve-csrs-for-group \
  --clusterrole=system:certificates.k8s.io:certificatesigningrequests:nodeclient \
  --group=system:bootstrappers \
  --kubeconfig admin.kubeconfig
```
4. Authorize kubelets to auto renew certificates on expiration:
```bash
kubectl create clusterrolebinding auto-approve-renewals-for-nodes \
  --clusterrole=system:certificates.k8s.io:certificatesigningrequests:selfnodeclient \
  --group=system:nodes \
  --kubeconfig admin.kubeconfig
```
5. Configure kubectl and kube-proxy on the worker node.
6. Configure kubelet to TLS bootstrap: bootstrap kubeconfig + `kubelet-config.yaml` + systemd unit file + kube-proxy.
7. Start worker services.
8. Approve CSR from control plane node.

### Ch. 12 - configuring kubectl
Need to wire in the `admin` user credentials to `kubectl`.

Each kubeconfig requires an API server to connect to => point it to our load balancer node.

### Ch. 13 - provision pod network (weave - deprecated)
I think the library just handles this.

### Ch. 14 - RBAC for kubelet authz
Need to configure RBAC permissions, so the API Server can connect to the kubelet APIs on each worker node.

`system:kube-apiserver-to-kubelet` ClusterRole:
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  annotations:
    rbac.authorization.kubernetes.io/autoupdate: "true"
  labels:
    kubernetes.io/bootstrapping: rbac-defaults
  name: system:kube-apiserver-to-kubelet
rules:
  - apiGroups:
      - ""
    resources:
      - nodes/proxy
      - nodes/stats
      - nodes/log
      - nodes/spec
      - nodes/metrics
    verbs:
      - "*"
```

Bind the new role to `system:kube-apiserver`:
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: system:kube-apiserver
  namespace: ""
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: system:kube-apiserver-to-kubelet
subjects:
  - apiGroup: rbac.authorization.k8s.io
    kind: User
    name: kube-apiserver
```

Both use the same `kubectl apply --kubeconfig admin.kubeconfig`.

### Ch. 15 - DNS cluster add-on
The add-on provides DNS based service discovery.
https://kubernetes.io/docs/tasks/administer-cluster/coredns/#installing-coredns

