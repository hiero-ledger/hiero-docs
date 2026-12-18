# Deployment

Choose a deployment path based on your environment and operational requirements.

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody>
<tr><td><strong>Hardware Requirements</strong></td><td>CPU, RAM, disk, and network specifications for each Block Node plugin profile and tier.</td><td><a href="block-node/deploy/block-node-hardware-specifications.md">block-node-hardware-specifications.md</a></td></tr>
<tr><td><strong>Choosing Block Node Plugins</strong></td><td>Which plugins a working Block Node needs, and which plugin profile fits your deployment.</td><td><a href="block-node/deploy/choosing-block-node-plugins.md">choosing-block-node-plugins.md</a></td></tr>
<tr><td><strong>Deploy with Solo Provisioner (Recommended)</strong></td><td>Single-command deployment on a cloud VM using Solo Provisioner with automated Kubernetes and Helm setup.</td><td><a href="block-node/deploy/solo-weaver-single-node-k8s-deployment.md">solo-weaver-single-node-k8s-deployment.md</a></td></tr>
<tr><td><strong>Manual Kubernetes Deployment</strong></td><td>Manual Helm install on a pre-existing single-node Kubernetes cluster for operators with an existing cluster.</td><td><a href="block-node/deploy/single-node-k8s-deployment.md">single-node-k8s-deployment.md</a></td></tr>
<tr><td><strong>Version Compatibility</strong></td><td>Block Node and Consensus Node version compatibility matrix for production and testnet deployments.</td><td><a href="block-node/deploy/version-compatibility.md">version-compatibility.md</a></td></tr>
<tr><td><strong>Zero-Downtime Upgrade</strong></td><td>Upgrade a production Block Node without interrupting block ingestion, using a secondary Block Node for failover.</td><td><a href="block-node/deploy/zero-downtime-upgrade.md">zero-downtime-upgrade.md</a></td></tr>
<tr><td><strong>Local Development Quickstart</strong></td><td>Build and run the Block Node locally for development and testing without a Kubernetes cluster.</td><td><a href="block-node/overview/docker-compose-quickstart.md">docker-compose-quickstart.md</a></td></tr>
</tbody></table>
