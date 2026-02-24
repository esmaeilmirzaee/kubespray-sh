ansible -i inventory/mycluster/hosts2.yml -m ping etcd -e ansible_user=fedora

```bash
ansible-playbook --inventory inventory/sahand-stg/inventory.yml --extra-vars @inventory/sahand-stg/custom_vars.yml --become --become-user root cluster.yml --flush-cache --check
```

* Installing `Cilium` using `oci` registry:
```bash
helm install cilium oci://quay.io/cilium/charts/cilium --version 1.17.13 --set kubeProxyReplacement=true --set routingMode=native --set autoDirectNodeRoutes=true --set ipv4NativeRoutingCIDR=10.233.64.0/18 -
-set hubble.enabled=true --set hubble.relay.enabled=true --set hubble.ui.enabled=true --set cluster.name="sahand-stg-inte
rnal" --namespace kube-system --set bpf.masquerade=true
```

what is ipam mode? Kubernetes vs Cilium?
```bash
cilium install \
  --version 1.17.6 \
  --set kubeProxyReplacement=true \
  --set routingMode=native \
  --set autoDirectNodeRoutes=true \
  --set ipv4NativeRoutingCIDR=10.233.64.0/18 \
  --set ipam.mode=cilium \
  --set ipv4NativeRoutingCIDR=10.233.64.0/18 \
  --set hubble.enabled=true \
  --set hubble.relay.enabled=true \
  --set hubble.ui.enabled=true \
  --set cluster.name=shiraz.internal
```

```bash
helm repo add cilium https://helm.cilium.io/
helm repo update
# --set enableIPv4Masquerade=false --set ipam.mode=cilium
helm install cilium cilium/cilium --version 1.17.6 --set kubeProxyReplacement=true --set routingMode=native --set autoDirectNodeRoutes=true --set ipv4NativeRoutingCIDR=10.233.64.0/18 --set hubble.enabled=true --set hubble.relay.enabled=true --set hubble.ui.enabled=true --set cluster.name="sahand-stg-internal" --namespace kube-system --set bpf.masquerade=true
```
```yaml
cat <<EOF > /opt/cilium-values.yml
namespace:
  - name: cilium-system
kubeProxyReplacement: true
routingMode: native
autoDirectNodeRoutes: true
ipv4NativeRoutingCIDR: 10.233.64.0/18
ipam:
  mode: cilium
hubble:
  enabled: true
  relay:
    enabled: true
  ui:
    enabled: true
cluster:
  name: sahand-stg-internal
EOF

helm repo add cilium https://helm.cilium.io/
helm repo update
helm install cilium cilium/cilium -f /opt/cilium-values.yml
```

```bash
CILIUM_CLI_VERSION=$(curl -s https://raw.githubusercontent.com/cilium/cilium-cli/main/stable.txt)
CLI_ARCH=amd64
if [ "$(uname -m)" = "aarch64" ]; then CLI_ARCH=arm64; fi
curl -L --fail --remote-name-all https://github.com/cilium/cilium-cli/releases/download/${CILIUM_CLI_VERSION}/cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}
sha256sum --check cilium-linux-${CLI_ARCH}.tar.gz.sha256sum
sudo tar xzvfC cilium-linux-${CLI_ARCH}.tar.gz /usr/local/bin
rm cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}
```

```bash
export CLUSTERNAME=sth-internal
```

```yaml
namespace:
  - name: cilium-system
kubeProxyReplacement: true
routingMode: native
autoDirectNodeRoutes: true
ipv4NativeRoutingCIDR: 10.233.64.0/18
ipam:
  mode: cilium
hubble:
  enabled: true
  relay:
    enabled: true
  ui:
    enabled: true
cluster:
  name: $CLUSTERNAME
```