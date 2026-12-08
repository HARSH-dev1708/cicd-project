## Block 3: k3s Cluster and Self-Hosted Runner

- **Pinned k3s version:** `v1.37.3+k3s1`

1. **Why does the worker join on the server's private IP and not its public IP?**
   Traffic stays inside the AWS VPC (avoiding public internet routing), is permitted by the self-referencing security group rule, and persists across instance stop/start cycles where public IPs change.

2. **What could someone do with your node token, and why does the token begin with a hash of the CA certificate?**
   Anyone with the token and port `6443` access could join a rogue node to the cluster and inspect or schedule workloads. The leading CA certificate hash lets the joining worker verify the API server's identity and prevent man-in-the-middle impersonation.

3. **What did `--tls-san` change, and what error would `kubectl` on your laptop show without it?**
   `--tls-san` added the server's public IP to the API server's TLS certificate Subject Alternative Names. Without it, `kubectl` rejects the connection with `x509: certificate is valid for 127.0.0.1, <private-ip>, not <public-ip>`.

4. **Why does the deploy job need a self-hosted runner on the cluster when CI runs on GitHub-hosted runners? What could a stranger do if they could run a job on it?**
   The deploy job needs direct `kubectl` access to the cluster using the local kubeconfig without exposing cluster credentials over the internet. Because the runner executes as `ubuntu` with passwordless `sudo` and cluster-admin access, a stranger running an untrusted workflow could hijack the server VM and take full control of the Kubernetes cluster.

5. **List the shortcuts in this block that you would change for production (at least four):**
   - Use a least-privilege Kubernetes `ServiceAccount` and `Role` instead of giving the runner `cluster-admin` kubeconfig access.
   - Run the runner on an isolated, ephemeral VM or container without passwordless `sudo` on the control-plane node.
   - Restrict API server port `6443` to specific trusted CIDRs or private VPN/bastion access instead of `0.0.0.0/0`.
   - Use a multi-node high-availability control plane with an external managed database (etcd/RDS) instead of single-node SQLite.
   - Use an Elastic IP or internal DNS name so server restarts do not invalidate TLS certificates or kubeconfigs.
