= Using helm repo add
```bash
helm repo add cilium https://helm.cilium.io/
helm install cilium cilium/cilium --version 1.17.12 --namespace kube-system --set kubeProxyReplacement=true --set kubeProxyReplacementHealthzBindAddress="0.0.0.0:10256" --set routingMode=native --set ipv4NativeRoutingCIDR="10.233.64.0/18" --set autoDirectNodeRoutes=true --set directRoutingSkipUnreachable=true --set bpf.masquerade=false --set bpf.hostLegacyRouting=false --set nodeinit.enabled=true --set ipam.mode=kubernetes --set prometheus.enabled=true --set hubble.enabled=true --set hubble.ui.enabled=true --set hubble.relay.enabled=true --set endpointRoutes.enabled=true
```

= Using OCI
```bash
helm install cilium oci://quay.io/cilium/charts/cilium --version 1.17.12 --namespace kube-system --set kubeProxyReplacement=true --set kubeProxyReplacementHealthzBindAddress="0.0.0.0:10256" --set routingMode=native --set ipv4NativeRoutingCIDR="10.233.64.0/18" --set autoDirectNodeRoutes=true --set directRoutingSkipUnreachable=true --set bpf.masquerade=false --set bpf.hostLegacyRouting=false --set nodeinit.enabled=true --set ipam.mode=kubernetes --set prometheus.enabled=true --set hubble.enabled=true --set hubble.ui.enabled=true --set hubble.relay.enabled=true --set endpointRoutes.enabled=true
```

= Installing Cilium command line
```bash
CILIUM_CLI_VERSION=$(curl -s https://raw.githubusercontent.com/cilium/cilium-cli/main/stable.txt)
CLI_ARCH=amd64
curl -L --fail --remote-name-all https://github.com/cilium/cilium-cli/releases/download/${CILIUM_CLI_VERSION}/cilium-linux-${CLI_ARCH}.tar.gz
tar xzvfC cilium-linux-${CLI_ARCH}.tar.gz /usr/local/bin
rm cilium-linux-${CLI_ARCH}.tar.gz
```

== OpenEBS
# Don't install OpenEBS Replicated Storage
--set engines.replicated.mayastor.enabled=false

# CustomResourceDefinitions = CRD
