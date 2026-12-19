+++
title = 'CKS Exam Notes'
date = 2026-08-24T20:28:50+02:00
draft = true
+++

## Intro

My CKS notes and lessons learnt the hard way. The exam: 2 hours, 15-20 hands-on tasks,
67% to pass, CKA required ([curriculum](https://github.com/cncf/curriculum/blob/master/CKS_Curriculum%20v1.34.pdf)).

| Domain | % | Topics to read |
|---|---|---|
| Cluster Setup | 10 | [NetworkPolicies](https://kubernetes.io/docs/concepts/services-networking/network-policies/) ([declare](https://kubernetes.io/docs/tasks/administer-cluster/declare-network-policy/), [recipes](https://github.com/ahmetb/kubernetes-network-policy-recipes), [editor](https://editor.networkpolicy.io/)), [CIS benchmark](https://www.cisecurity.org/benchmark/kubernetes/) with [kube-bench](https://github.com/aquasecurity/kube-bench), [Ingress TLS](https://kubernetes.io/docs/concepts/services-networking/ingress/#tls), [node metadata](https://kubernetes.io/docs/tasks/administer-cluster/securing-a-cluster/#restricting-cloud-metadata-api-access), [ports](https://kubernetes.io/docs/reference/networking/ports-and-protocols/), [NodeRestriction](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/#noderestriction), [etcd](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/#securing-etcd-clusters), [Dashboard](https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/#accessing-the-dashboard-ui), verify binaries ([download](https://kubernetes.io/releases/download/), [checksum example](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/)) |
| Cluster Hardening | 15 | [RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/), ServiceAccounts ([concepts](https://kubernetes.io/docs/concepts/security/service-accounts/), [configure](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/), [admin](https://kubernetes.io/docs/reference/access-authn-authz/service-accounts-admin/)), API access ([overview](https://kubernetes.io/docs/reference/access-authn-authz/controlling-access/), [anonymous](https://kubernetes.io/docs/reference/access-authn-authz/authentication/#anonymous-requests), [kubelet authn/authz](https://kubernetes.io/docs/reference/access-authn-authz/kubelet-authn-authz/)), [client cert via CSR](https://kubernetes.io/docs/tasks/tls/certificate-issue-client-csr/), [kubeadm upgrade](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/) |
| System Hardening | 15 | [AppArmor](https://kubernetes.io/docs/tutorials/security/apparmor/), [seccomp](https://kubernetes.io/docs/tutorials/security/seccomp/), [kernel constraints](https://kubernetes.io/docs/concepts/security/linux-kernel-security-constraints/), [sysctls](https://kubernetes.io/docs/tasks/administer-cluster/sysctl-cluster/), kubelet ([config file](https://kubernetes.io/docs/tasks/administer-cluster/kubelet-config-file/), [kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/kubelet-integration/)), [container runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/), [SELinux](https://www.redhat.com/en/topics/linux/what-is-selinux) ([check](https://docs.oracle.com/cd/E17952_01/mysql-5.7-en/selinux-checking.html)) |
| Microservice Vulnerabilities | 20 | PSS ([standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/), [admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/), [ns labels](https://kubernetes.io/docs/tasks/configure-pod-container/enforce-standards-namespace-labels/), [cluster-wide](https://kubernetes.io/docs/tasks/configure-pod-container/enforce-standards-admission-controller/)), [securityContext](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/), Secrets ([concepts](https://kubernetes.io/docs/concepts/configuration/secret/), [kubectl](https://kubernetes.io/docs/tasks/configmap-secret/managing-secret-using-kubectl/), [config file](https://kubernetes.io/docs/tasks/configmap-secret/managing-secret-using-config-file/), [in pods](https://kubernetes.io/docs/tasks/inject-data-application/distribute-credentials-secure/), [encrypt at rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/)), sandboxes ([RuntimeClass](https://kubernetes.io/docs/concepts/containers/runtime-class/), [gVisor](https://gvisor.dev/docs/user_guide/containerd/quick_start/), [Kata](https://katacontainers.io/)), [Gatekeeper](https://github.com/open-policy-agent/gatekeeper), mTLS ([Cilium](https://docs.cilium.io/en/stable/security/network/encryption/#gsg-encryption), [Cilium policy](https://docs.cilium.io/en/stable/security/policy/language/), [Istio PeerAuthentication](https://istio.io/latest/docs/reference/config/security/peer_authentication/), [Istio migration](https://istio.io/latest/docs/tasks/security/authentication/mtls-migration/)) |
| Supply Chain Security | 20 | [ImagePolicyWebhook](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/#imagepolicywebhook), [Trivy](https://github.com/aquasecurity/trivy) ([SBOM](https://trivy.dev/latest/docs/supply-chain/sbom/)), [bom](https://github.com/kubernetes-sigs/bom), [Kubesec](https://kubesec.io/), [KubeLinter](https://docs.kubelinter.io/), [Checkov](https://github.com/bridgecrewio/checkov), [hadolint](https://github.com/hadolint/hadolint), base images ([best practices](https://docs.docker.com/build/building/best-practices/), [multi-stage](https://docs.docker.com/build/building/multi-stage/)), [pull policy](https://kubernetes.io/docs/concepts/containers/images/#image-pull-policy), [ephemeral containers](https://kubernetes.io/docs/concepts/workloads/pods/ephemeral-containers/), [signed artifacts](https://kubernetes.io/docs/tasks/administer-cluster/verify-signed-artifacts/), [docker group](https://github.com/zealvora/certified-kubernetes-security-specialist/blob/main/domain-5-supply-chain-security/docker-security.md#docker-group-security) |
| Monitoring, Logging, Runtime | 20 | [Auditing](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/), Falco ([docs](https://falco.org/docs/), [rules](https://falco.org/docs/concepts/rules/basic-elements/), [fields](https://falco.org/docs/reference/rules/supported-fields/), [Falco 101](https://learn.sysdig.com/falco-101), [training](https://falco.org/training/), [new rule lab](https://github.com/kubesimplify/cks-certification/tree/main/falco/newrule)), [immutable containers](https://kubernetes.io/blog/2018/03/principles-of-container-app-design/) |

Bookmarks for the exam: [bmuschko review guide](https://github.com/bmuschko/cks-study-guide/blob/master/app-b/exam-review-guide.adoc), [allowed docs](https://docs.linuxfoundation.org/tc-docs/certification/important-instructions-cks), [Securing a Cluster](https://kubernetes.io/docs/tasks/administer-cluster/securing-a-cluster/), [Security Checklist](https://kubernetes.io/docs/concepts/security/security-checklist/), [kubectl quick ref](https://kubernetes.io/docs/reference/kubectl/quick-reference/), [JSONPath](https://kubernetes.io/docs/reference/kubectl/jsonpath/), flags for [kubelet](https://kubernetes.io/docs/reference/command-line-tools-reference/kubelet/), [kube-apiserver](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-apiserver/) and [etcd](https://etcd.io/docs/latest/op-guide/configuration/), [kubeadm patches](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/control-plane-flags/#patches), [manual certs](https://kubernetes.io/docs/tasks/administer-cluster/certificates/), [Pod spec](https://kubespec.dev/kubernetes/v1/Pod).

## Where to practice

Free / already paid for:

- [killer.sh](https://killer.sh) - 2 simulator sessions are included with the exam purchase, each
  available for 36h. Harder than the real exam, so use them last (~1 week before the exam)
- [Killercoda: Killer Shell CKS](https://killercoda.com/killer-shell-cks) - free browser scenarios
  per topic (apiserver, Falco, AppArmor, NetworkPolicy, ...). Good for daily practice
  (e.g. [apiserver misconfigured](https://killercoda.com/killer-shell-cks/scenario/apiserver-misconfigured))
- [ViktorUJ/cks](https://github.com/ViktorUJ/cks) - single labs (`TASK=10 make run_cks_task`) and
  full mock exams (`TASK=01 make run_cks_mock`) with `time_left` and `check_result` for scoring.
  Runs in your own AWS account (EC2 spot by default), so don't forget `make delete_cks_mock`
  - mocks: [01](https://github.com/ViktorUJ/cks/blob/master/tasks/cks/mock/01/README.MD),
    [02](https://github.com/ViktorUJ/cks/blob/master/tasks/cks/mock/02/README.MD),
    [03](https://github.com/ViktorUJ/cks/blob/master/tasks/cks/mock/03/README.MD),
    [04](https://github.com/ViktorUJ/cks/blob/master/tasks/cks/mock/04/README.MD)
- [CK-X](https://github.com/sailor-sh/CK-X) - local Docker-based exam simulator with timed mode,
  no cloud account needed. Security coverage is thin for CKS, use it to get used to the exam format
- [killer-sh/cks-course-environment](https://github.com/killer-sh/cks-course-environment) - build
  your own kubeadm cluster to practice Falco, AppArmor and audit logs on real nodes
- [kubesimplify/cks-certification](https://github.com/kubesimplify/cks-certification) - scenarios
  to run on your own cluster
- [bmuschko/cks-study-guide](https://github.com/bmuschko/cks-study-guide) - manifests and exercises
  from the O'Reilly "Certified Kubernetes Security Specialist (CKS) Study Guide" book, one folder per chapter

Skip multiple-choice courses and "dumps", the exam is 100% hands-on.

Suggested order: Killercoda daily (RBAC, NetworkPolicy, Falco) → ViktorUJ labs on weak topics →
ViktorUJ mocks 01-04 with a timer → killer.sh session 1 → fix gaps → killer.sh session 2.

## Falco

Prioritize hands-on practice with Falco. Rule syntax:
[basic elements](https://falco.org/docs/concepts/rules/basic-elements/),
[supported fields](https://falco.org/docs/reference/rules/supported-fields/).

```bash
# list all loaded rules
falco -L

# it can take a while until Falco prints output, -U/--unbuffered speeds it up
falco -U | grep <pattern>
```

Task: Detect /dev/mem Access:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo3
spec:
  replicas: 1
  selector:
    matchLabels:
      app: demo3
  template:
    metadata:
      labels:
        app: demo3
    spec:
      containers:
      - name: busybox
        image: busybox
        command: ["/bin/sh", "-c", "while true; do cat /dev/mem; sleep 10; done"]
        securityContext:
          privileged: true
```

```bash
cat custom-rules.yaml
```

```yaml
customRules:
  custom-rules.yaml: |-
      - rule:  Detect /dev/mem Access
        desc: Detect processes that attempt to read /dev/mem
        condition: evt.type in (open, openat, openat2) and fd.name=/dev/mem
        output: "Process %proc.name accessed /dev/mem (command=%proc.cmdline user=%user.name container=%container.id image=%container.image.repository)"
        priority: WARNING
        tags: [security]
```

```bash
helm repo add falcosecurity https://falcosecurity.github.io/charts
helm install falco -f custom-rules.yaml falcosecurity/falco
```

```text
15:29:12.407913729: Warning Process cat accessed /dev/mem (command=cat /dev/mem user=root container=197922127b6f image=docker.io/library/busybox) container_id=197922127b6f container_name=busybox container_image_repository=docker.io/library/busybox container_image_tag=latest k8s_pod_name=demo3-54464dfb94-t28qr k8s_ns_name=default
```

how to find existing rule:

```console
root@controlplane:/etc/falco$ grep -ri "Terminal shell in container"
falco_rules.local.yaml:- rule: Terminal shell in container
falco_rules.yaml:    unique to your environment. The rule "Terminal shell in container" that fires when using "kubectl exec" is more Kubernetes
falco_rules.yaml:- rule: Terminal shell in container
```

> Copy the rule to `falco_rules.local.yaml` and modify it there. `falco_rules.yaml` gets overwritten
> on upgrade, and the local file is loaded later, so a rule with the same name overrides the default one.
> Restart Falco afterwards: `systemctl restart falco`

## kube-apiserver

Enable an admission plugin, e.g. [NodeRestriction](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/#noderestriction):

```bash
vim /etc/kubernetes/manifests/kube-apiserver.yaml

# append to the existing list (don't replace it)
--enable-admission-plugins=NodeRestriction,<existing-plugins>
```

If it doesn't come back after the change, check the logs:

```bash
crictl ps -a | grep kube-apiserver
crictl logs <container-id>
ls /var/log/pods /var/log/containers

# kubelet logs
journalctl -u kubelet
tail -f /var/log/syslog | grep apiserver
journalctl | grep apiserver
```

## crictl and strace

```bash
crictl ps
crictl ps -n1                    # only the latest container
crictl ps --id f86cd629e71c
crictl pods --id cab6dafd045d5
crictl pods --name collector1
crictl inspect <container-id> | grep -i '"pid"'
```

With the PID, use strace to find [syscalls](https://man7.org/linux/man-pages/man2/syscalls.2.html).
strace writes to stderr, so redirect it before `grep`:

```bash
strace -f -p <pid> 2>&1 | grep -i kill
# or only trace the syscall you need
strace -f -p <pid> -e trace=kill
```

## Audit policy from scratch

https://github.com/moabukar/CKS-Exercises-Certified-Kubernetes-Security-Specialist/tree/main/1-cluster-setup

## Ingress

https://github.com/moabukar/CKS-Exercises-Certified-Kubernetes-Security-Specialist/tree/main/2-cluster-hardening

## Verify platform binaries

Search `shasum` in k8s docs. If you see:

```text
shasum: standard input: no properly formatted SHA checksum lines found
```

there must be **2 spaces** between the checksum and the file name:

```bash
echo "$(cat kube-apiserver.sha256)  kube-apiserver" | shasum -a 256 --check

# or with a file in "<sha>  <file>" format
cat sha.txt
sha512sum -c sha.txt
```

## Certificates / CSR

```bash
# create key and CSR for a new user (CN = user name)
openssl genrsa -out myuser.key 2048
openssl req -new -key myuser.key -subj "/CN=myuser" -out myuser.csr

# view the CSR
openssl req -in myuser.csr -noout -text

cat <<EOF > csr.yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: myuser
spec:
  request: $(base64 < myuser.csr | tr -d "\n")
  signerName: kubernetes.io/kube-apiserver-client
  usages:
  - client auth
EOF

k apply -f csr.yaml
k certificate approve myuser
k get csr myuser -o jsonpath='{.status.certificate}' | base64 -d > myuser.crt
```

Group membership comes from `O=` in the subject, e.g. user `jill` in group `observer`:

```bash
openssl req -new -key jill.key -subj "/CN=jill/O=observer" -out jill.csr
```

Add the user to kubeconfig and verify:

```bash
k config set-credentials jill --client-key=jill.key --client-certificate=jill.crt --embed-certs=true
k config set-context jill --cluster=kubernetes --user=jill
k --context jill auth whoami   # Username: jill, Groups: [observer system:authenticated]
```

See [Issue a Certificate for a Kubernetes API Client Using A CertificateSigningRequest](https://kubernetes.io/docs/tasks/tls/certificate-issue-client-csr/)

## RBAC

(focus on it and practice daily) CKA/CKS filter by topic

```bash
k create rolebinding -h | grep namespace
  kubectl create rolebinding NAME --clusterrole=NAME|--role=NAME [--user=username] [--group=groupname] [--serviceaccount=namespace:serviceaccountname] [--dry-run=server|client|none] [options]
```

Because of this there are 4 different RBAC combinations and 3 valid ones:

- Role + RoleBinding (available in single Namespace, applied in single Namespace)
- ClusterRole + ClusterRoleBinding (available cluster-wide, applied cluster-wide)
- ClusterRole + RoleBinding (available cluster-wide, applied in single Namespace)
- Role + ClusterRoleBinding (NOT POSSIBLE: available in single Namespace, applied cluster-wide)

Test:

```bash
k auth can-i delete deployments --as system:serviceaccount:ns1:pipeline -n ns1 # YES
```

Instead of testing one by one:

```bash
k -n applications auth can-i --list=true --as=smoke
```

```bash
kubectl apply -f https://raw.githubusercontent.com/ViktorUJ/cks/refs/heads/master/tasks/cks/mock/01/k8s-6/scripts/task11.yaml
```

- update existing permissions for SA dev in Namespaces rbac-1:
  - delete verb delete for pods
  - add verb watch for pods
- create new role dev in rbac-2 Namespaces:
  - resource configmaps, verbs = get,list
- create rolebinding dev in rbac-2, sa = dev in rbac-1 Namespace , role = dev
- create pod dev-rbac NS=rbac-1 image = viktoruj/cks-lab, command = sleep 60000, SA=dev

Exercises from the CKS study guide book:

Bind a Role to the group (not the user!) `observer` in `default` with `get,list,watch` on
pods, configmaps and secrets:

```bash
k -n default create role observe --verb=get,list,watch --resource=pods,configmaps,secrets
k -n default create rolebinding observe --role=observe --group=observer

k --context jill get configmaps   # works
k --context jill get nodes        # Forbidden: User "jill" cannot list resource "nodes"
```

Pod that calls the API with its ServiceAccount token in a loop:

```bash
k create ns t23
k -n t23 create sa api-call
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: service-list
  namespace: t23
spec:
  serviceAccountName: api-call
  containers:
  - name: service-list
    image: alpine/curl:3.14
    command: ['sh', '-c', 'while true; do curl -k -m 5 -H "Authorization: Bearer $(cat /var/run/secrets/kubernetes.io/serviceaccount/token)" https://kubernetes.default.svc.cluster.local/api/v1/namespaces/default/services; sleep 10; done']
```

`k -n t23 logs service-list` shows `403 Forbidden` until the SA gets only the permission it needs:

```bash
k create clusterrole list-services --verb=list --resource=services
k -n default create rolebinding list-services --clusterrole=list-services --serviceaccount=t23:api-call
```

Disable token automount and pass the token yourself:

```bash
k -n t23 create token api-call   # short-lived token, paste it into the curl command
```

```yaml
spec:
  automountServiceAccountToken: false
```

## Network policies

(focus on it and practice daily) CKA/CKS filter by topic
Also practice on homelab

NP: Enable traffic from all ns WITH label hello=world

```bash
```

Default deny all ingress in a namespace
([docs](https://kubernetes.io/docs/concepts/services-networking/network-policies/#default-policies)):

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
spec:
  podSelector: {}
  policyTypes:
  - Ingress
```

Allow ingress to `tier=backend` on TCP 3000 only from `tier=frontend` pods in namespaces with `app=orion`.
`namespaceSelector` and `podSelector` in the same `from` item = AND, as separate items (`- podSelector`) = OR:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-ingress
  namespace: g04
spec:
  podSelector:
    matchLabels:
      tier: backend
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          app: orion
      podSelector:
        matchLabels:
          tier: frontend
    ports:
    - protocol: TCP
      port: 3000
```

Setup for this example:
`k apply -f https://raw.githubusercontent.com/bmuschko/cks-study-guide/master/ch02/network-policy/setup.yaml`

Netpol deny for all outgoing traffic from all pods in ns=app,except DNS (port=53, tcp+udp)

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-out
  namespace: app
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  - ports:
    - protocol: TCP
      port: 53
    - protocol: UDP
      port: 53
```

Netpol which allows egress traffic to all IPs (0.0.0.0/0 ) except 1.1.1.1 and only affect Pods with label `trust=nope`
TIP: find a mask for IP so we can use it in `except`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: metadata-server
  namespace: default
spec:
  podSelector:
    matchLabels:
      trust: nope
  policyTypes:
  - Egress
  egress:
  - to:
    - ipBlock:
        cidr: 0.0.0.0/0
        except:
          - 1.1.1.1/32
```

## Passing parameters to Kubelet through systemd unit file

Where kubelet gets its config on kubeadm clusters:

- `/usr/lib/systemd/system/kubelet.service.d/10-kubeadm.conf` - systemd drop-in
- `/var/lib/kubelet/kubeadm-flags.env` - extra flags
- `/var/lib/kubelet/config.yaml` - KubeletConfiguration

Change kubelet config for all nodes through kubeadm:

```bash
kubectl -n kube-system edit cm kubelet-config

# on every node
kubeadm upgrade node phase kubelet-config
systemctl daemon-reload
systemctl restart kubelet
```

## Upgrade cluster

E.g. from `v1.33.4` to `v1.34.1`. Control plane first:

```bash
k get node
k drain <cp-node> --ignore-daemonsets

apt update
apt-mark unhold kubeadm
apt install -y kubeadm=1.34.1-1.1
apt-mark hold kubeadm

kubeadm upgrade plan
kubeadm upgrade apply v1.34.1

apt-mark unhold kubelet kubectl
apt install -y kubelet=1.34.1-1.1 kubectl=1.34.1-1.1
apt-mark hold kubelet kubectl

systemctl daemon-reload
systemctl restart kubelet
k uncordon <cp-node>
```

Then every worker (`drain`/`uncordon` from the control plane):

```bash
k drain <worker> --ignore-daemonsets
ssh <worker>

apt update
apt-mark unhold kubeadm
apt install -y kubeadm=1.34.1-1.1
apt-mark hold kubeadm
kubeadm upgrade node

apt-mark unhold kubelet kubectl
apt install -y kubelet=1.34.1-1.1 kubectl=1.34.1-1.1
apt-mark hold kubelet kubectl
systemctl daemon-reload
systemctl restart kubelet
exit

k uncordon <worker>
```

## gVisor

## appArmor

https://apparmor.net/getting-started/confine-your-application/#put-the-profile-in-complain-mode

> Each time AppArmor denies an operation, it logs the event.
Depending on your system configuration, events may appear in the kernel
log, syslog, auditd, or journald:

```bash
sudo journalctl -fx -k --grep=apparmor
```

find current installed profiles:

```bash
apparmor_status
# or
aa-status | grep -f <list-items-to-grep>
# or
sudo cat /sys/kernel/security/apparmor/profiles | grep custom

# load profile (NOTE: usually need to do on every node)
apparmor_parser /root/profile

scp /root/profile node01:/root/profile
ssh node01 apparmor_parser -r /root/profile
```

## Supply chain (Trivy, bom)

```bash
trivy image --help | grep format
trivy image --severity HIGH,CRITICAL nginx:1.19
trivy image --format json --output result.json alpine:3.15
# report in CycloneDX format
trivy image --format cyclonedx --output result.cdx alpine:3.15
```

Generate SBOM with `bom`:

```bash
bom generate --image registry.k8s.io/kube-apiserver:v1.31.0 --format json --output kube-apiserver.spdx.json
```

## kubectl tips

At the start of the exam add aliases to `~/.bashrc`, so they work in every terminal:

```bash
alias kgp='kubectl get pods'
export dry='--dry-run=client -o yaml'
```

Refresh YAML structure with `k explain` instead of searching the docs:

```bash
k explain pods.spec | grep -C5 nodeName
k explain pods.spec.securityContext
k explain deployments.spec.template.spec
```

Copy/paste from [kubectl quick reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/):

```bash
alias kx='f() { [ "$1" ] && kubectl config use-context $1 || kubectl config current-context ; } ; f'
alias kn='f() { [ "$1" ] && kubectl config set-context --current --namespace $1 || kubectl config view --minify | grep namespace | cut -d" " -f6 ; } ; f'
```

Filter by field instead of `grep`:

```bash
kubectl get pods --field-selector=metadata.name=test
```

Find all images to scan (jsonpath recursive descent `..image`):

```bash
kubectl get deploy -o=jsonpath='{range .items[*]}{.metadata.name}{" -> "}{..image}{"\n"}{end}'
kubectl get deploy -o=custom-columns="NAME:.metadata.name,IMAGE:..image"
```

Find all securityContexts of pods/containers:

```bash
kubectl get pods -o=custom-columns='N:metadata.name,PSC:..securityContext'
```

Generate YAML instead of writing it by hand:

```bash
k run tmp --image=nginx $dry > pod.yaml
k create deploy web --image=nginx $dry > deploy.yaml
k -n t23 get pod service-list -o yaml > pod.yaml   # edit and re-apply
```

Pod fields can't be changed in place, recreate it:

```bash
k replace --force -f pod.yaml
k delete pod tmp --force --grace-period=0   # don't wait 30s
```

Explore any field without the docs:

```bash
k explain pod.spec --recursive | less
```

Debug from a throwaway pod:

```bash
k run tmp --rm -it --restart=Never --image=busybox -- wget -qO- -T2 http://web.default
```

Recent events, newest last:

```bash
k get events -A --sort-by=.lastTimestamp | tail
```

## vim tips

```bash
echo "set ai et sw=2 ts=2 sts=2" >> ~/.vimrc
```

- `ai` = autoindent - copy indent from current line when starting a new line
- `et` = expandtab - insert spaces instead of a tab
- `sw` = shiftwidth - number of spaces for each indent step (`>>`, `<<`)
- `ts` = tabstop - number of spaces a tab counts for
- `sts` = softtabstop - number of spaces inserted when pressing Tab

Open a terminal in vertical split to run `k explain pods.spec.securityContext` while editing:

```vim
:vert term
```

Insert command output into the file:

```vim
:r!echo -n "hi\!" | base64 | tr -d "\n"
```

## Trivy

For exam it's useful to grep list of CVE:

```bash
trivy image httpd:2.4.39-alpine | grep -E "CVE-2021-28831|CVE-2016-9841"
```

Also to find images simpler:

```bash
k -n applications get pod -oyaml | grep image:

# but
k get --help | grep custom
```

## kube-bench

To run very special check on master (control-plane):

```bash
kube-bench run --targets master --check 1.3.2
```

## docker/podman

Create two Docker containers sharing the same PID namespace

```bash
docker run --rm --name app1 -d nginx:alpine sleep infinity

# --pid=""  : Set the PID (Process) Namespace mode for the container,
#             'container:<name|id>': joins another container's PID namespace
#             'host': use the host's PID namespace inside the container

docker run --name app2 --pid=container:app1 -d nginx:alpine sleep infinity
```

Podman:

```bash
podman run -d --name app1 nginx:alpine sleep infinity

podman run -d --name app2 --pid=container:app1 nginx:alpine sleep infinity

podman exec -it app1 sh
/ # ps aux
PID   USER     TIME  COMMAND
    1 root      0:00 sleep infinity
    5 root      0:00 sleep infinity
    9 root      0:00 sh
   14 root      0:00 ps aux
```

## ImagePolicyWebhook setup

`vim /etc/kubernetes/manifests/kube-apiserver.yaml`

```yaml
spec:
  containers:
  - command:
    - kube-apiserver
    - --enable-admission-plugins=NodeRestriction,ImagePolicyWebhook
    - --admission-control-config-file=/etc/kubernetes/policywebhook/admission_config.json
```

## Image Use Digest

```bash
k set image deploy crazy-deployment httpd=httpd@sha256:c7b8040505e2e63eafc82d37148b687ff488bf6d25fc24c8bf01d71f5b457531
```

## Extra

### Install containerd and k8s 1.32 on ubuntu 24.04

1. Create t3.small ec2 instance based on ubuntu, because we need at least 2GB RAM for k8s.

https://github.com/zealvora/certified-kubernetes-security-specialist/blob/main/domain-1-cluster-setup/kubeadm-install.md

### Related materials

Study guides:

- https://github.com/stackrox/Kubernetes_Security_Specialist_Study_Guide#cluster-hardening---15
- https://github.com/ramanagali/Interview_Guide/blob/main/CKS_Preparation_Guide.md
- https://github.com/walidshaari/Certified-Kubernetes-Security-Specialist
- https://github.com/zealvora/certified-kubernetes-security-specialist/
- https://github.com/jangroth/kubernetes-certification-notes/blob/main/cks/studycard.md
- https://github.com/techiescamp/cks-certification-guide
- https://github.com/kubesimplify/cks-certification
- [Prepare for the CKS exam in 2025](https://medium.com/@kienlt.qn/prepare-for-the-certified-kubernetes-security-specialist-cks-exam-in-2025-b8bdcac60e4b)

Videos:

- [Kubernetes CKS Full Course Theory + Practice + Browser Scenarios](https://www.youtube.com/watch?v=d9xfB5qaOfg)
- https://www.youtube.com/watch?v=_l232KiJHNA
