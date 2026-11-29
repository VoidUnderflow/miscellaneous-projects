https://github.com/mmumshad/kubernetes-the-hard-way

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

##### ServiceAccounts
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



