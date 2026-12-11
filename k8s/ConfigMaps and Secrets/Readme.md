# ConfigMaps and Secrets

<sub>[Back to Kubernetes](../Readme.md#content)</sub>

**A ConfigMap holds ordinary settings for your app, and a Secret holds sensitive values such as passwords. Both keep configuration out of the container image.** The same image can then run in test and production with different settings. In Spring terms, they replace values baked into `application.properties`.

## A minimal pair

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: checkout-config
data:
  LOG_LEVEL: info
---
apiVersion: v1
kind: Secret
metadata:
  name: checkout-db
stringData:
  DB_PASSWORD: change-me      # stored base64-encoded
```

The Pod refers to both by name:

```yaml
spec:
  containers:
    - name: checkout
      image: registry.example.com/checkout:2.0
      envFrom:
        - configMapRef:
            name: checkout-config   # LOG_LEVEL becomes an env variable
      volumeMounts:
        - name: db
          mountPath: /etc/db        # file /etc/db/DB_PASSWORD
          readOnly: true
  volumes:
    - name: db
      secret:
        secretName: checkout-db
```

## Where they live in the cluster

Read the picture from the top. You apply the YAML, and the **API server** checks your permissions and stores both objects in **etcd**, the control plane's database. Nothing reaches a node yet. When the `checkout` Pod is scheduled to a node, that node's **kubelet** reads the ConfigMap and Secret through the API server, only for Pods on its own node. It injects them as the Pod starts: `LOG_LEVEL` as an environment variable, the password as a file. A Secret volume is kept in the node's memory, not written to its disk.

![configmap-secret.svg](images/configmap-secret.svg)

| ConfigMap | Secret |
| --- | --- |
| Log level, public endpoint, feature flag | Password, access token, private key |
| No secrecy at all | Needs restricted access and encryption at rest |

## How a Secret is protected

Follow the password through four places:

- **In your YAML file:** plain. `stringData` is clear text, and `data` is only base64, which anyone can decode (`echo Y2hhbmdlLW1l | base64 -d` prints `change-me`). Never commit this file to git as is.
- **In etcd:** unencrypted by default. Turn on encryption at rest, ideally with a cloud KMS key. Managed clusters often do; check yours.
- **Through the API server:** only users and service accounts that [RBAC](../RBAC/Readme.md) allows to read Secrets in that namespace can see the value. Anyone allowed to create Pods there can mount any of its Secrets, so treat that right as Secret access too.
- **On the node:** the kubelet keeps it in memory and gives it only to the Pod that uses it. Root on the node or a shell in that container can still read it.

So teams keep the real value elsewhere: in an external store such as HashiCorp Vault or AWS Secrets Manager, synced into the cluster by External Secrets Operator or the Secrets Store CSI Driver. Or they commit only an encrypted file with Sealed Secrets or SOPS.

### Common surprises

- **Env variables are frozen.** Editing a ConfigMap does not change the environment of a running container. Restart the Pods, for example with `kubectl rollout restart deployment checkout`. Mounted files update after a short delay (never with `subPath`), and your app must re-read them.
- **A missing object blocks the Pod.** If a referenced ConfigMap or Secret does not exist, the container does not start until it does, unless the reference is marked `optional: true`.
- **Same namespace only.** A Pod can only use ConfigMaps and Secrets from its own namespace.

# Sources

- [Kubernetes — ConfigMaps and update behavior](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Kubernetes — Secrets, encoding, storage, and mounted updates](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Kubernetes — Good practices for Secrets](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [Kubernetes — Encrypting confidential data at rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/)
- [External Secrets Operator](https://external-secrets.io/latest/)
- [Secrets Store CSI Driver](https://secrets-store-csi-driver.sigs.k8s.io/)
- [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets)
- [SOPS](https://getsops.io/)
