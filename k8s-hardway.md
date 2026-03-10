# Notes

## SETUP
- Created 4 t3.small instances with latest ubuntu image.

- Had issues with SSHing into the ec2 instances from my laptop. Because of the dynamic IPs for my laptop from ISP, I couldn't configure static IP or CIDR on securtiy group. Tried various options, finally setteled with opening SSH port to all traffic. 

- I tried to change the hostname on the machines
```
sudo hostnamectl set-hostname jumpbox-sbadiger-k8s

echo 'preserve_hostname: true' | sudo tee /etc/cloud/cloud.cfg.d/99_preserve_hostname.cfg

sudo vim /etc/hosts
# Add your hostname to the 127.0.0.1 line, e.g.:
127.0.0.1 localhost your-new-hostname.localdomain your-new-hostname

sudo reboot
```

- Cleaned the directory structure and also the zshrc file and shortcuts.

# TUTORIALS

## Prerequistes
- Setup VMs. 

## Setup Jumpbox
- clone kubernetes-the-hard-way
- install kubernetes binaries
    - client: etcdctl, kubectl
    - cni-plugins: bunch of network plugins ex: dhcp
    - controller: etcd, kube-apiserver, kube-controller-manager, kube-scheduler
    - worker: containerd, kubelet, containerd-shim-runc-v2, crictl, kube-proxy, runc
- install kubectl binary (already installed, move it to /usr/local/bin)

## Provisioning Compute Resources
- Created a machines.txt file with FQDN and HOSTNAME of all kubernetes nodes
- Configured the SSH access. 
    - Created a ssh key in jumpbox
    - Added the ssh key in all 3 nodes as authorized hosts. `/root/.ssh/authorized_keys`
    - Had to update the `/etc/ssh/sshd_config` file to allow root based login and restart `ssh` service
        ```
        PermitRootLogin prohibit-password
        PubkeyAuthentication yes
        ```
    - Verify hostnames of all the nodes:
    ```
        root@jumpbox-sbadiger-k8s:~/kubernetes-the-hard-way# \
        while read IP FQDN HOST SUBNET; do      \
            ssh -n root@${IP} hostname --fqdn   \ 
        done < machines.txt                     \
        
        server-sbadiger-k8s.local
        node-0-sbadiger-k8s.local
        node-1-sbadiger-k8s.local
    ```
    - Update the `/etc/hosts` in jumpbox to be able to access the kubernetes nodes using hostname
    ```
    cat /etc/hosts

    127.0.0.1       localhost
    127.0.1.1       jumpbox

    # The following lines are desirable for IPv6 capable hosts
    ::1     localhost ip6-localhost ip6-loopback
    ff02::1 ip6-allnodes
    ff02::2 ip6-allrouters

    # Kubernetes The Hard Way
    172.31.19.229 server-sbadiger-k8s.local server-sbadiger-k8s
    172.31.18.97 node-0-sbadiger-k8s.local node-0-sbadiger-k8s
    172.31.26.61 node-1-sbadiger-k8s.local node-1-sbadiger-k8s

    ssh -i /root/.ssh/id_ed25519 root@server-sbadiger-k8s
    ssh -i /root/.ssh/id_ed25519 root@node-0-sbadiger-k8s
    ssh -i /root/.ssh/id_ed25519 root@node-1-sbadiger-k8s
    ```

## Provisioning a CA (Certificate Authority) and Generating TLS Certificates

- Generate TLS certificates for - kube-apiserver, kube-controller-manager, kube-scheduler, kubelet, and kube-proxy.
- A CA can be used to generate additional TLS certificates for other components.
- Generate a key using openssl - `openssl genrsa -out ca.key 4096` | creates `ca.key`
- Generate a certificate using the ca.key - `openssl req -x509 -new -sha512 -noenc -key ca.key -days 3653 -config ca.conf -out ca.crt` | creates `ca.crt`
- Create Client & Server Certificates - for each component create a private key, certificate request, a signed SSL certificate.
- Copy `ca.crt`, node's `*.crt` & `*.key` to node-0-sbadiger and node-1-sbadiger-k8s

## Generate Kubeconfig files for authentication

- Generate Kubeconfig files for node-0-sbadiger-k8s, node-1-sbadiger-k8s, kube-proxy, kube-controller-manager, kube-scheduler, admin.
- Distribute the kubeproxy's and node's kubeconfig file to respective nodes.
- Distribute the admin.kubeconfig, kube-controller-manager.kubeconfig and kube-scheduler.kubeconfig to the server-sbadiger-k8s node.

## Generating the Data Encryption Config and Key

- Generate a simple encryption key - `export ENCRYPTION_KEY=$(head -c 32 /dev/urandom | base64)`
- Replace the secret with the encryption key in the `kind: EncryptionConfiguration` file in the repo.
- Copy the encryption-config.yaml encryption config file to each controller instance.

## Bootstrapping the etcd Cluster

- Install the etcd binaries. Configure the etcd server. Start the etcd server. Verify.

### Bootstrapping the Kubernetes Control Plane
- In this lab you will bootstrap the Kubernetes control plane. The following components will be installed on the server machine: Kubernetes API Server, Scheduler, and Controller Manager.
- Install Kubecontroller Binaries. Configure the kube-apiserver, kube-controller-manager, kube-scheduler. Start the controller services. Verify.
```
root@server-sbadiger-k8s:~# systemctl is-active kube-apiserver
active
root@server-sbadiger-k8s:~# systemctl is-active kube-scheduler
active
root@server-sbadiger-k8s:~# systemctl is-active kube-controller-manager
active
root@server-sbadiger-k8s:~# kubectl cluster-info   --kubeconfig admin.kubeconfig
Kubernetes control plane is running at https://127.0.0.1:6443
```

- `curl --cacert ca.crt https://server-sbadiger-k8s.local:6443/version` 
  - Initially the curl from jumpbox to server node failed. I had to add a security rule to allow TCP traffic from port 6443.
  - Next, the TLS validations failed. 
    - curl error logs
    ```
        *  subjectAltName does not match server-sbadiger-k8s.local
        * SSL: no alternative certificate subject name matches target host name 'server-sbadiger-k8s.local'
        * Closing connection
        * TLSv1.3 (OUT), TLS alert, close notify (256):
        curl: (60) SSL: no alternative certificate subject name matches target host name 'server-sbadiger-k8s.local'
        More details here: https://curl.se/docs/sslcerts.html
    ```
    - This was happening because the address in the certificate doesn't include the name that I changed the hostname with.
    ```
        root@server-sbadiger-k8s:~# openssl x509 -in /var/lib/kubernetes/kube-api-server.crt -text -noout | grep -A 1 "Subject Alternative Name"
            X509v3 Subject Alternative Name:
                IP Address:127.0.0.1, IP Address:10.32.0.1, DNS:kubernetes, DNS:kubernetes.default, DNS:kubernetes.default.svc, DNS:kubernetes.default.svc.cluster, DNS:kubernetes.svc.cluster.local, DNS:server.kubernetes.local, DNS:api-server.kubernetes.local
    ```
    - I fixed the ca.conf file with the modified names for server and nodes. Regenerated the certificates, keys, kubeconfigs. Distributed the newly generated files to all nodes. Restarted the services in the control plane. And finally I was able to do curl with the modified hostname.
    ```
        root@jumpbox-sbadiger-k8s:~/kubernetes-the-hard-way# curl --cacert ca.crt https://server-sbadiger-k8s.local:6443/version
        {
        "major": "1",
        "minor": "32",
        "gitVersion": "v1.32.3",
        "gitCommit": "32cc146f75aad04beaaa245a7157eb35063a9f99",
        "gitTreeState": "clean",
        "buildDate": "2025-03-11T19:52:21Z",
        "goVersion": "go1.23.6",
        "compiler": "gc",
        "platform": "linux/amd64"
        }
    ```

## Bootstrapping the Kubernetes Worker Nodes
- In this lab you will bootstrap two Kubernetes worker nodes. The following components will be installed: runc, container networking plugins, containerd, kubelet, and kube-proxy.

- worker nodes were having issues with connecting to the api-server
    ```
    systemctl status kubelet
    ● kubelet.service - Kubernetes Kubelet
        Loaded: loaded (/etc/systemd/system/kubelet.service; enabled; preset: enabled)
        Active: active (running) since Sat 2026-02-28 21:00:35 UTC; 8min ago
        Docs: https://github.com/kubernetes/kubernetes
    Main PID: 2895 (kubelet)
        Tasks: 13 (limit: 2213)
        Memory: 22.1M (peak: 23.8M)
            CPU: 4.710s
        CGroup: /system.slice/kubelet.service
                └─2895 /usr/local/bin/kubelet --config=/var/lib/kubelet/kubelet-config.yaml --kubeconfig=/var/lib/kubelet/k>

    Feb 28 21:09:20 node-0-sbadiger-k8s kubelet[2895]: I0228 21:09:20.014467    2895 csi_plugin.go:887] Failed to contact AP>
    Feb 28 21:09:20 node-0-sbadiger-k8s kubelet[2895]: I0228 21:09:20.069859    2895 kubelet_node_status.go:368] "Setting no>
    Feb 28 21:09:20 node-0-sbadiger-k8s kubelet[2895]: I0228 21:09:20.070722    2895 kubelet_node_status.go:687] "Recording >
    Feb 28 21:09:20 node-0-sbadiger-k8s kubelet[2895]: I0228 21:09:20.070784    2895 kubelet_node_status.go:687] "Recording >
    lines 1-15
    ```
    - The server IP was incorrect.
    ```
    root@node-0-sbadiger-k8s:~# grep "server:" /var/lib/kubelet/kubeconfig
    server: https://server.kubernetes.local:6443
    ```
    - Edit the kubeconfig and update the server address.
    ```
    root@jumpbox-sbadiger-k8s:~# ssh root@server-sbadiger-k8s   "kubectl get nodes --kubeconfig admin.kubeconfig"
        NAME                  STATUS   ROLES    AGE   VERSION
        node-0-sbadiger-k8s   Ready    <none>   96s   v1.32.3
        node-1-sbadiger-k8s   Ready    <none>   11s   v1.32.3
    ```

## Resuming (after couple of weeks) | TLS Problems 
- Debugging info can be found [here](https://kubernetes.io/docs/tasks/debug/debug-cluster/troubleshoot-kubectl/#tls-problems).
- Unable to connect to server
- Renewed the kubeconfig by repeating [these](https://github.com/kelseyhightower/kubernetes-the-hard-way/blob/master/docs/10-configuring-kubectl.md#the-admin-kubernetes-configuration-file) steps. Didn't seem to help. kubectl wasn't able to connect to the server.
```
root@jumpbox-sbadiger-k8s:~/kubernetes-the-hard-way# kubectl version
Client Version: v1.32.3
Kustomize Version: v5.5.0
Unable to connect to the server: dial tcp: lookup server.kubernetes.local on 127.0.0.53:53: server misbehaving
```
unable to get nodes as well.
```
root@jumpbox-sbadiger-k8s:~/kubernetes-the-hard-way# kubectl get nodes
E0309 22:10:20.565562    1221 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://server.kubernetes.local:6443/api?timeout=32s\": dial tcp: lookup server.kubernetes.local on 127.0.0.53:53: server misbehaving"
E0309 22:10:20.568261    1221 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://server.kubernetes.local:6443/api?timeout=32s\": dial tcp: lookup server.kubernetes.local on 127.0.0.53:53: server misbehaving"
E0309 22:10:20.570737    1221 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://server.kubernetes.local:6443/api?timeout=32s\": dial tcp: lookup server.kubernetes.local on 127.0.0.53:53: server misbehaving"
E0309 22:10:20.573311    1221 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://server.kubernetes.local:6443/api?timeout=32s\": dial tcp: lookup server.kubernetes.local on 127.0.0.53:53: server misbehaving"
E0309 22:10:20.576000    1221 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://server.kubernetes.local:6443/api?timeout=32s\": dial tcp: lookup server.kubernetes.local on 127.0.0.53:53: server misbehaving"
Unable to connect to the server: dial tcp: lookup server.kubernetes.local on 127.0.0.53:53: server misbehaving
```

Looks like the culprit was the kubeconfig / certificate expiration:
```
root@jumpbox-sbadiger-k8s:~/kubernetes-the-hard-way# kubectl config view --flatten --output 'jsonpath={.clusters[0].cluster.certificate-authority-data}' | base64 -d | openssl x509 -noout -dates
notBefore=Feb 28 20:36:52 2026 GMT
notAfter=Feb 29 20:36:52 2036 GMT
```

The certificate has more details, it is just encoded in base64 that's why we won't see it if we grep it. In order to view the certificate completely, run this command:
```
kubectl config view --flatten --output 'jsonpath={.clusters[0].cluster.certificate-authority-data}' | base64 -d | openssl x509 -text -noout
Certificate:
........
........
........
```
I had to do the following steps to renew the certificates:
- Delete all the old certificates, keys and certificate-requests files.
- Generate the ca configuration files using the ca.conf file as a reference. I used the openssl commands.
- Create client certs: `certs=("admin" "node-0-sbadiger-k8s" "node-1-sbadiger-k8s" "kube-proxy" "kube-scheduler" "kube-controller-manager" "kube-api-server" "service-accounts")`
- Created crt,csr and key files for all clients: `ls -1 *.crt *.key *.csr`
- Copied the crt and key files to worker nodes.
- Copied the ca.key,ca.crt, kube-api-server.key, kube-api-server.crt, service-accounts.key, service-accounts.crt to api-server node.
- Revelation: Looks like I didn't had to recreate the certificates. I had to just recreate the kubeconfig files.
- Creating kube-config files.
    - Generate Client kube-config files by following [these](https://github.com/kelseyhightower/kubernetes-the-hard-way/blob/master/docs/05-kubernetes-configuration-files.md#the-kubelet-kubernetes-configuration-file) steps.
    - Generate kube-config files for kube-controller-manager, kube-scheduler, admin.
    - Distribute the kubeconfig files -  Copy the kubelet & kube-proxy kube-config files to worker nodes.
    - Distribute the kubeconfig files -  Copy the admin, kube-scheduler & kube-controller-manager's kube-config files to api-server node.
- Takeway-1 - there is a kubeconfig file for each components, which are tied to their respective certificates and keys. We just have the kube-config file of the server to make calls to api-server. And internally, all the components also communicate through the kube-config files. Robust security. But in production use-cases, who rotates these - certs, keys and kubeconfig files periodically?
- Generating the data encryption config and key.
- Tried kubectl version at this point, still couldn't reach the server.
```
root@jumpbox-sbadiger-k8s:~/kubernetes-the-hard-way# kubectl version
Client Version: v1.32.3
Kustomize Version: v5.5.0
Unable to connect to the server: dial tcp: lookup server.kubernetes.local on 127.0.0.53:53: server misbehaving
```
- On server, [moved all the keys, certs to](https://github.com/kelseyhightower/kubernetes-the-hard-way/blob/master/docs/08-bootstrapping-kubernetes-controllers.md#configure-the-kubernetes-api-server) `/var/lib/kubernetes`
- On server, [move all the kubeconfig files to](https://github.com/kelseyhightower/kubernetes-the-hard-way/blob/master/docs/08-bootstrapping-kubernetes-controllers.md#configure-the-kubernetes-controller-manager) `/var/lib/kubernetes`
- Restart all the services - `systemctl restart kube-apiserver kube-controller-manager kube-scheduler`
- Still not able to reach the server.
- Takeway-2 - the certificate was actually valid for another 10 years. I mistook it as one day validity. Bummer!
- The hash in certifcate was different for jumpbox vs api-server node. 
JUMPBOX:
```
root@jumpbox-sbadiger-k8s:~/kubernetes-the-hard-way# kubectl config view --raw -o jsonpath='{.clusters[0].cluster.certificate-authority-data}' | base64 -d | openssl x509 -noout -fingerprint
SHA1 Fingerprint=8C:91:97:14:E4:5D:8A:7B:CB:FC:AC:53:58:29:FE:D6:4E:12:69:2F
```
SERVER:
```
root@server-sbadiger-k8s:~# openssl x509 -noout -fingerprint -in /var/lib/kubernetes/ca.crt
SHA1 Fingerprint=2D:2A:35:B4:B9:FC:3B:FF:1A:BC:B9:37:1A:42:40:FF:C3:A1:6B:0A
root@server-sbadiger-k8s:~#
```
- The fix:
Since the 2D:2A... fingerprint is the one currently living on your server and in your local file directory, that is your "Source of Truth." Your kubeconfig is simply out of date, holding onto the old 8C:91... reference.

To fix this, you need to point your kubeconfig to the correct ca.crt file.

```
root@jumpbox-sbadiger-k8s:~/kubernetes-the-hard-way# kubectl config set-cluster kubernetes-the-hard-way \
  --certificate-authority=/root/kubernetes-the-hard-way/ca.crt \
  --embed-certs=true
Cluster "kubernetes-the-hard-way" set.

root@jumpbox-sbadiger-k8s:~/kubernetes-the-hard-way# kubectl config view --raw -o jsonpath='{.clusters[0].cluster.certificate-authority-data}' | base64 -d | openssl x509 -noout -fingerprint
SHA1 Fingerprint=2D:2A:35:B4:B9:FC:3B:FF:1A:BC:B9:37:1A:42:40:FF:C3:A1:6B:0A
```

### Pod Networking
- Directly modifying the ip table on the nodes.
- IP tables on the server node:
```
root@server-sbadiger-k8s:~# ip route show
default via 172.31.16.1 dev ens5 proto dhcp src 172.31.19.229 metric 100
10.200.0.0/24 via 172.31.18.97 dev ens5
10.200.1.0/24 via 172.31.26.61 dev ens5
172.31.0.2 via 172.31.16.1 dev ens5 proto dhcp src 172.31.19.229 metric 100
172.31.16.0/20 dev ens5 proto kernel scope link src 172.31.19.229 metric 100
172.31.16.1 dev ens5 proto dhcp scope link src 172.31.19.229 metric 100
```

On worker nodes, before & after:
```
BEFORE
root@node-1-sbadiger-k8s:~# ip route show
default via 172.31.16.1 dev ens5 proto dhcp src 172.31.26.61 metric 100
172.31.0.2 via 172.31.16.1 dev ens5 proto dhcp src 172.31.26.61 metric 100
172.31.16.0/20 dev ens5 proto kernel scope link src 172.31.26.61 metric 100
172.31.16.1 dev ens5 proto dhcp scope link src 172.31.26.61 metric 100

AFTER
root@node-1-sbadiger-k8s:~# ip route show
default via 172.31.16.1 dev ens5 proto dhcp src 172.31.26.61 metric 100
10.200.0.0/24 via 172.31.18.97 dev ens5
172.31.0.2 via 172.31.16.1 dev ens5 proto dhcp src 172.31.26.61 metric 100
172.31.16.0/20 dev ens5 proto kernel scope link src 172.31.26.61 metric 100
172.31.16.1 dev ens5 proto dhcp scope link src 172.31.26.61 metric 100
```

## Smoke Tests
- I wasn't able to create the nginx pods.
- kube-controller-manager had incorrect server name in it's kube-config file.
```
Mar 09 23:59:01 server-sbadiger-k8s kube-controller-manager[14440]: E0309 23:59:01.401124   14440 leaderelection.go:436] error retrieving resource lock kube-system/kube-controller-manager: Get "https://server.kubernetes.local:6443/apis/coordination.k8s.io/v1/namespaces/kube-system/leases/kube-controller-manager?timeout=5s": dial tcp: lookup server.kubernetes.local on 127.0.0.53:53: server misbehaving
```
- updated the server name in kube-controller-manager's kubeconfig file.
```
sudo sed -i 's/server.kubernetes.local/server-sbadiger-k8s.local/g' /var/lib/kubernetes/kube-controller-manager.kubeconfig
```
-  Instead of doing them one by one, you can run this command in the directory where your configs are stored to fix everything at once:
```
cd /var/lib/kubernetes/
sudo sed -i 's/server.kubernetes.local/server-sbadiger-k8s.local/g' *.kubeconfig
```
- Kubelet was not able to reach the control plane, as it also had incorrect server name.
```
sudo sed -i 's/server.kubernetes.local/server-sbadiger-k8s.local/g' /var/lib/kubelet/kubeconfig
systemctl restart kubelet kube-proxy
```
- Port forward and logs -f were not working. I opened all the ports and traffic for the SG. Then it worked.
```
1. The Request Flow

When you run kubectl logs, the traffic follows this path:

Jumpbox sends a request to the API Server (Port 6443).

API Server looks up which node the Pod is sitting on (e.g., node-0).

API Server initiates a new connection to that Worker Node on port 10250 (the Kubelet API).

The Kubelet grabs the logs from the container and sends them back to the API Server, which sends them to you.
```

---------------------------------------------------------------------------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Key learnings

## Commands 
- sed, ssh-copy-id, ssh-gen, 
- `while <condition>; do done`
- `cat hosts >> /etc/hosts`
- Remote file updates from one machine to others in a loop through ssh command
```
    while read IP FQDN HOST SUBNET; do
        scp hosts root@${HOST}:~/
        ssh -n \
            root@${HOST} "cat hosts >> /etc/hosts"
    done < machines.txt
```
- How to initialize and access a list in bash/zsh 
```
certs=("admin" "node-0" "node-1")
echo ${certs[1]}
echo ${certs[2]}
...
```
- Substituting the values for environment variables -  `envsubst` is a built-in command-line utility in Unix-like operating systems that substitutes the values of environment variables into text from standard input and writes the result to standard output.

## Config files & Directories

- `/root`
- `~/.ssh/authorized_hosts`
- `/etc/ssh/sshd_config`
- `/dev/urandom` is a special file in Unix-like operating systems that serves as an interface to the kernel's cryptographically secure pseudorandom number generator (CSPRNG). When you read from this device, you get a stream of high-quality, non-blocking random bytes.
- `/etc/hosts`
- `/etc/resolv.conf`

### Concepts
- **How to ssh into machines using the public keys?**
- **DNS Lookups**
    - `/etc/hosts` vs `/etc/resolv.conf` | both play a key role in hostname resolution, but they work at fundamentally different levels -- one is a static override, the other points your system to external DNS servers.
    - `/etc/hosts` 
        - This is a plain text file that maps IP addresses directly to hostnames with no network call needed. The format is simple: an IP address followed by one or more hostnames. It has the highest priority in name resolution — if a hostname is found here, the system stops and never queries DNS.
        - Static lookup table
        - Managed by sysadmin
        - Scope is local machine only.
        - Instant lookup, no network calls.
        - Use Case: overrides, dev/test, local names
        - First spot for lookup for an address.

    - `/etc/resolv.conf`
        - This file doesn't store hostname mappings — it tells your system which DNS servers to ask when a name can't be found locally. It's often auto-populated by DHCP.
        - DNS Resolver configuration
        - Managed by DHCP / Network Manager / Sysadmin.
        - Scope - points to global dns infrastructure. ex: 8.8.8.8 
    - How They Work Together: Say you run curl http://api in your terminal:
        - The resolver checks /etc/hosts for api — found → uses that IP immediately, done.​
        - If not found in /etc/hosts, it reads /etc/resolv.conf, picks nameserver 8.8.8.8, and sends a DNS query for api.example.com (appending the search domain).​
        - If DNS resolves it, your system connects. If not, you get a "Name or service not known" error.
    - The order of these lookups is controlled by a third file, /etc/nsswitch.conf, which typically contains hosts: files dns — meaning check files (/etc/hosts) first, then dns (/etc/resolv.conf). You can swap the order there if needed

- **More about DNS and lookups**
  - 8.8.8.8 is Google's primary public DNS resolver, a free service launched by Google in 2009 under the name Google Public DNS. It's one of the most widely used DNS servers in the world.
  - The DNS servers use "Anycast routing". In this method, globally dispersed servers all have the same IP. The lookups rely on broadway gateway protocol to be able to find the nearest server (shorest/best route). By this, the requests automatically reach the geographically divided nearest server. 
  - Other type of routing methods - Unicast, Broadcast, Multicast, Anycast.
  - BGP Protocol doesn't use Djkstras to determine the best route. In order to rely on Djkstra's one must have complete view of the graph. Whereas, BGP determines the route based on pre-determined weights. At every point, it chooses the hop with highest weight. 
  - The modern way of looking up the addresses from a machine relies on a stub resolver. Example, the contents of the `/etc/resolv.conf` could be as such.
  ```
  nameserver 127.0.0.53
  options edns0 trust-ad
  search us-west-2.compute.internal
  ```
  - `systemd-resolved` - Rather than every application independently contacting an external DNS server, `systemd-resolved` sits in the middle as a local stub resolver listening on 127.0.0.53:53. Applications send DNS queries to it, and it handles the rest — caching, forwarding, fallback, and DNSSEC validation.
  - The `options` with `edns0` is Extension mechanism for DNS. 
  - `search us-west-2.compute.internal` adds the address as suffix for hostname based lookups.

- **PKI: Public Key Infrastructure** 
- **What is OpenSSL (Open Source Secure Sockets Layer)**
    - It is a widely used, open source software library that implements the transport layer security (TLS) and secure sockets layer (SSL) protocols. These protocols provide robust cryptographic functions, including encryption, key generation and certificate management.
- **Certificate mangement in Kubernetes cluster is managed by the `cert-manager`**
```
In a Kubernetes cluster, cert-manager is a specialized controller that automates the management and issuance of TLS certificates. If you’ve ever manually run openssl commands to generate CSRs (Certificate Signing Requests) or manually renewed a certificate before it expired, cert-manager is the tool designed to replace those manual tasks.

https://gemini.google.com/share/6eeeae254e85
```
- **Kubernetes Secrets - a general purpose CR for sensitve information like passwords, tokens and certificates.**
    - In Kubernetes, Secrets are objects designed to store and manage sensitive information—such as passwords, OAuth tokens, ssh keys, and TLS certificates.

    - Their primary role is to decouple sensitive data from the application code or container images, allowing you to rotate credentials without rebuilding your software.

    - The tokens/certs/passwords are stored as Base64 encoded strings. The Reality: Anyone with access to the Secret can run echo "base64_string" | base64 --decode and see your password or private key in plain text immediately.

    - *How to secure information in secret?* 
      - Encryption at Rest - You must configure the Kubernetes API server with an EncryptionConfiguration. This tells Kubernetes to encrypt the Secret data before writing it to etcd (the cluster's database). Without this, an attacker with access to your etcd backups has all your certificates and passwords.
      - Use a KMS (Key Management Service) - For production-grade security, you integrate Kubernetes with a Cloud KMS (like AWS KMS, Google Cloud KMS, or Azure Key Vault). Kubernetes uses a "Master Key" from the KMS to encrypt the "Data Encryption Keys" (DEK) that encrypt your Secrets.
      - Secret injection from a vault is another option.

- **Linux directories and files**
  ![Linux File System](./linux-fs.png "Linux File System")
  - https://gemini.google.com/app/47257ef4434d157f

- **Logging in Linux**
  - Difference between `journalctl` and `/var/log/messages` https://gemini.google.com/app/c9fcf24c61819cc7
  - Think of journalctl as the modern, high-tech command center for your Linux logs, while /var/log/messages is more like a traditional paper filing cabinet. If you’re running a modern Linux distribution (like Ubuntu, Fedora, or CentOS/RHEL 7+), your system is likely using systemd. journalctl is the specialized tool designed to talk to the systemd-journald service, which collects and stores log data.
  - jorunalctl scope:	Everything (Kernel, Boot, Services, Apps) | `/var/log/messages` scope:	Mostly general system events.
  - command - `journalctl -u kube-apiserver`| `cat /var/log/messages`
  - 

- **Kubernetes RBAC**
![Kubernetes RBAC Objects](./k8s-rbac.png "Kubernetes RBAC Objects")
  - Role-Based Access Control (RBAC) is the security framework Kubernetes uses to manage who can do what within your cluster. Instead of giving every user or service full "root" access, RBAC allows you to follow the Principle of Least Privilege: giving individuals exactly the amount of access they need to do their jobs, and nothing more
  - The RBAC model in Kubernetes uses four primary types of objects:
    - `Role`: Defines a set of permissions within a specific namespace. It specifies what actions (verbs like get, list, watch, create) can be performed on which resources (like pods, services. 
    - `ClusterRole`: Similar to a Role, but it is a non-namespaced resource. It can be used to grant permissions across the entire cluster or for non-namespaced resources (like nodes).
    - `RoleBinding`: Grants the permissions defined in a Role to a user, group, or service account within a specific namespace. 
    - `ClusterRoleBinding`: Grants the permissions defined in a ClusterRole to a user, group, or service account across the entire cluster.


## Cleanup Steps
- Remove the security group inbound rules.
- Turn off / terminate the instances.

