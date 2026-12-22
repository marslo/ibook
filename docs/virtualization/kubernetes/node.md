<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [list node names](#list-node-names)
  - [list docker images running in node](#list-docker-images-running-in-node)
  - [list all Ready nodes](#list-all-ready-nodes)
  - [list nodes metrcs](#list-nodes-metrcs)
  - [find jenkins orphan pod](#find-jenkins-orphan-pod)
- [with status](#with-status)
- [list node with label](#list-node-with-label)
  - [list node with multiple labels](#list-node-with-multiple-labels)
  - [update label of node](#update-label-of-node)
- [show](#show)
  - [show with labels](#show-with-labels)
  - [show particular labels](#show-particular-labels)
  - [show with particular columns](#show-with-particular-columns)
  - [show only scheduled nodes](#show-only-scheduled-nodes)
  - [show common/diff images between nodes](#show-commondiff-images-between-nodes)
  - [show with IP address](#show-with-ip-address)
- [delete node](#delete-node)
  - [re-join](#re-join)
- [label](#label)
  - [cleanup label](#cleanup-label)
  - [copy label](#copy-label)
- [sort](#sort)
  - [sort via kubelet version](#sort-via-kubelet-version)
- [troubleshooting](#troubleshooting)
  - [swap partition is still active even after commenting out fstab](#swap-partition-is-still-active-even-after-commenting-out-fstab)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

{% hint style='tip' %}
> references:
> - [Labels and Selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)
{% endhint %}


## list node names
```bash
$ kubectl get no --no-headers -o=custom-columns=NAME:.metadata.name

# or
$ kubectl get nodes -o 'jsonpath={.items[*].metadata.name} | fmt -1
```

### list docker images running in node

> [!NOTE|label:references:]
> - [List container images in Kubernetes cluster with SIZE (like docker image ls)](https://stackoverflow.com/a/64920893/2940319)

```bash
$ kubectl get node <NODE_NAME> -o json | jq -re '.status.images[] | select(.names[1]) | .names[1]'
```

### list all Ready nodes

> [!NOTE|label:references:]
> - [* JSONPath to list all nodes in ready state except the ones which are tainted?](https://stackoverflow.com/a/66931164/2940319)
> - [* list node status with jq](https://stackoverflow.com/a/58710967/2940319)
> - [Kubectl Get Nodes: Why and How to Use It](https://loft.sh/blog/kubectl-get-nodes-why-and-how-to-use-it/)
> - [Checking Kubernetes node status](https://www.ibm.com/docs/en/mvi/1.1.1?topic=environment-checking-kubernetes-node-status)
> - [Viewing and finding resources](https://kubernetes.io/docs/reference/kubectl/cheatsheet/#viewing-and-finding-resources)
>   ```bash
>   # Check which nodes are ready
>   $ JSONPATH='{range .items[*]}{@.metadata.name}:{range @.status.conditions[*]}{@.type}={@.status};{end}{end}' \
>     && kubectl get nodes -o jsonpath="$JSONPATH" | grep "Ready=True"
>   ```
>
> - see also
>   - [* imarslo : list all ready pods](./pod.html#list-all-ready-pods)

```bash
$ kubectl get nodes -o json | jq -r '.items[] | select(.spec.taints|not) | select(.status.conditions[].reason=="KubeletReady" and .status.conditions[].status=="True") | .metadata.name'
node-vm1
node1
node10
node11
node15
node4
node6
node8
node9
```

- list status
  ```bash
  $ kubectl get nodes -o jsonpath='{range .items[*]} {.metadata.name} {"\t"} {.status.conditions[?(@.type=="Ready")].status} {"\t"} {.spec.taints[].effect} {"\n"} {end}' | awk '$2=="True"' | awk '$3 != "NoSchedule"'
    node-vm1    True
    node1       True
    node10      True
    node11      True
    node15      True
    node4       True
    node6       True
    node8       True
    node9       True

  $ kubectl get nodes -o jsonpath='{range .items[*]} {.metadata.name} {"\t"} {.status.conditions[?(@.type=="Ready")].status} {"\t"} {.spec.taints[].effect} {"\n"} {end}' | awk '$2=="True"'
    node-vm1    True
    node1       True
    node10      True
    node11      True
    node15      True
    node2       True    NoSchedule
    node3       True    NoSchedule
    node4       True
    node5       True    NoSchedule
    node6       True
    node8       True
    node9       True
  ```

### list nodes metrcs

> [!NOTE]
> references:
> - [Need simple kubectl command to see cluster resource usage](https://github.com/kubernetes/kubernetes/issues/17512#issuecomment-313059207)

```bash
$ kubectl get no --no-headers -o=custom-columns=NAME:.metadata.name | xargs -I {} sh -c 'echo   {} ; kubectl describe node {} | grep Allocated -A 5 | grep -ve Event -ve Allocated -ve percent -ve -- ; echo '

# alias
$ alias util='kubectl get no --no-headers -o=custom-columns=NAME:.metadata.name | fmt -1 | xargs -I {} sh -c '\''echo   {} ; kubectl describe node {} | grep Allocated -A 5 | grep -ve Event -ve Allocated -ve percent -ve -- ; echo '\'''

# simple way
$ kubectl describe nodes | grep 'Name:\|  cpu\|  memory'
# or
$ kubectl describe nodes | grep 'Name:\|Allocated' -A 5 | grep 'Name\|memory'
# or
$ kubectl describe nodes | awk '/Allocated resources/,/Events/' | grep -v "^Events:"
# or with node name
$ kubectl describe nodes | sed -n '/^Allocated /,/^Events:/ { /^  [^(]/ p; } ; /^Name: / p'
```

- [others](https://github.com/kubernetes/kubernetes/issues/17512#issuecomment-317757388)
  ```bash
  $ alias util='kubectl get nodes --no-headers | awk '\''{print $1}'\'' | xargs -I {} sh -c '\''echo {} ; kubectl describe node {} | grep Allocated -A 5 | grep -ve Event -ve Allocated -ve percent -ve -- ; echo '\'''

  # Get CPU request total (we x20 because because each m3.large has 2 vcpus (2000m) )
  alias cpualloc='util | grep % | awk '\''{print $1}'\'' | awk '\''{ sum += $1 } END { if (NR > 0) { print sum/(NR*20), "%\n" } }'\'''

  # Get mem request total (we x75 because because each m3.large has 7.5G ram )
  alias memalloc='util | grep % | awk '\''{print $5}'\'' | awk '\''{ sum += $1 } END { if (NR > 0) { print sum/(NR*75), "%\n" } }'\'''
  ```

- [cluster-wide allocation](https://github.com/kubernetes/kubernetes/issues/17512#issuecomment-370269116)
  ```bash
  $ kubectl get po --all-namespaces -o=jsonpath="{range .items[*]}{.metadata.namespace}:{.metadata.name}{'\n'}{range .spec.containers[*]}  {.name}:{.resources.requests.cpu}{'\n'}{end}{'\n'}{end}"
  ```

- [script](https://github.com/kubernetes/kubernetes/issues/17512#issuecomment-367212930)
  ```bash
  #!/bin/bash

  set -e

  KUBECTL="kubectl"
  NODES=$($KUBECTL get nodes --no-headers -o custom-columns=NAME:.metadata.name)

  function usage() {
    local node_count=0
    local total_percent_cpu=0
    local total_percent_mem=0
    local readonly nodes=$@

    for n in $nodes; do
      local requests=$($KUBECTL describe node $n | grep -A2 -E "^\\s*CPU Requests" | tail -n1)
      local percent_cpu=$(echo $requests | awk -F "[()%]" '{print $2}')
      local percent_mem=$(echo $requests | awk -F "[()%]" '{print $8}')
      echo "$n: ${percent_cpu}% CPU, ${percent_mem}% memory"

      node_count=$((node_count + 1))
      total_percent_cpu=$((total_percent_cpu + percent_cpu))
      total_percent_mem=$((total_percent_mem + percent_mem))
    done

    local readonly avg_percent_cpu=$((total_percent_cpu / node_count))
    local readonly avg_percent_mem=$((total_percent_mem / node_count))

    echo "Average usage: ${avg_percent_cpu}% CPU, ${avg_percent_mem}% memory."
  }

  usage $NODES
  ```

- [script](https://github.com/kubernetes/kubernetes/issues/17512#issuecomment-1325137987)
  ```bash
  function kusage() {
      # Function returning resources usage on current kubernetes cluster
    local node_count=0
    local total_percent_cpu=0
    local total_percent_mem=0

      echo "NODE\t\t CPU_allocatable\t Memory_allocatable\t CPU_requests%\t Memory_requests%\t CPU_limits%\t Memory_limits%\t"
    for n in $(kubectl get nodes --no-headers -o custom-columns=NAME:.metadata.name); do
      local requests=$(kubectl describe node $n | grep -A2 -E "Resource" | tail -n1 | tr -d '(%)')
          local abs_cpu=$(echo $requests | awk '{print $2}')
      local percent_cpu=$(echo $requests | awk '{print $3}')
          local node_cpu=$(echo $abs_cpu $percent_cpu | tr -d 'mKi' | awk '{print int($1/$2*100)}')
          local allocatable_cpu=$(echo $node_cpu $abs_cpu | tr -d 'mKi' | awk '{print int($1 - $2)}')
          local percent_cpu_lim=$(echo $requests | awk '{print $5}')
          local requests=$(kubectl describe node $n | grep -A3 -E "Resource" | tail -n1 | tr -d '(%)')
          local abs_mem=$(echo $requests | awk '{print $2}')
      local percent_mem=$(echo $requests | awk '{print $3}')
          local node_mem=$(echo $abs_mem $percent_mem | tr -d 'mKi' | awk '{print int($1/$2*100)}')
          local allocatable_mem=$(echo $node_mem $abs_mem | tr -d 'mKi' | awk '{print int($1 - $2)}')
          local percent_mem_lim=$(echo $requests | awk '{print $5}')
      echo "$n\t ${allocatable_cpu}m\t\t\t ${allocatable_mem}Ki\t\t ${percent_cpu}%\t\t ${percent_mem}%\t\t\t ${percent_cpu_lim}%\t\t ${percent_mem_lim}%\t"

      node_count=$((node_count + 1))
      total_percent_cpu=$((total_percent_cpu + percent_cpu))
      total_percent_mem=$((total_percent_mem + percent_mem))
    done

    local avg_percent_cpu=$((total_percent_cpu / node_count))
    local avg_percent_mem=$((total_percent_mem / node_count))

    echo "Average usage (requests) : ${avg_percent_cpu}% CPU, ${avg_percent_mem}% memory."
  }
  ```

### find jenkins orphan pod

```bash
$ command kubectl get pods -A -l jenkins=slave --no-headers | while read -r ns name rest; do
  age=${rest##* }
  log=$(command kubectl -n "${ns}" logs --since=1m --all-containers "${name}" 2>/dev/null)
  command rg -q 'Unknown client name' <<< "${log}" || continue
  url=$(command rg -m1 'Locating server among' <<< "${log}" | command rg -o 'https?://[^], ]*[^], /]' | paste -sd, -)
  printf '%s\t%s\t%s\n' "${name}" "${url:--}" "${age}"
done

# results
# jenkins-kube-27mtj  http://10.110.100.1 46d
# jenkins-kube-595dr  http://10.110.100.1 100d
```

```bash
# with namespace and ndeo name
$ command kubectl get pods -A -l jenkins=slave --no-headers | while read -r ns name rest; do
  age=${rest##* }
  log=$(command kubectl -n "${ns}" logs --since=1m --all-containers "${name}" 2>/dev/null)
  command rg -q 'Unknown client name' <<< "${log}" || continue
  url=$(command rg -m1 'Locating server among' <<< "${log}" | command rg -o 'https?://[^], ]*[^], /]' | paste -sd, -)
  node=$(command kubectl -n "${ns}" get pod "${name}" -o jsonpath='{.spec.nodeName}' 2>/dev/null)
  printf '%s\t%s\t%s\t%s\t%s\n' "${ns}" "${name}" "${url:--}" "${age}" "${node:--}"
done

# or including both orphan and terminated pods
$ command kubectl get pods -A -l jenkins=slave --no-headers | while read -r ns pod rest; do
  age="${rest##* }"
  out="$( command kubectl -n "${ns}" logs --since=1m --all-containers --ignore-errors "${pod}" 2>&1 )"
  if   command rg -q 'Unknown client name' <<< "${out}"; then kind='orphan'
  elif command rg -q 'is terminated'       <<< "${out}"; then kind='terminated'
  else continue
  fi
  info="$( command kubectl -n "${ns}" get pod "${pod}" -o jsonpath='{.spec.nodeName}|{.status.containerStatuses[?(@.state.running)].name}|{.spec.containers[*].env[?(@.name=="JENKINS_URL")].value}' 2>/dev/null )"
  IFS='|' read -r node running envUrl <<< "${info}"
  test 'terminated' = "${kind}" && test -n "${running}" && continue
  url="$( command rg -m1 'Locating server among' <<< "${out}" | command rg -o 'https?://[^], ]*[^], /]' | paste -sd, - )"
  test -n "${url}" || url="$( command rg -o 'https?://[^], ]*[^], /]' <<< "${envUrl}" | sort -u | paste -sd, - )"
  printf '%s\t%s\t%s\t%s\t%s\n' "${ns}" "${pod}" "${url:--}" "${age}" "${node:--}"
done
```

## with status

```bash
$ kubectl get nodes -o jsonpath='{range .items[*]} {.metadata.name} {"\t"} {.status.conditions[?(@.type=="Ready")].status} {"\t"} {.spec.taints[].effect} {"\n"} {end}'
  node-vm1    True
  node1       True
  node10      True
  node11      True
  node12      Unknown   NoSchedule
  node13      Unknown   NoSchedule
  node14      Unknown   NoSchedule
  node15      True
  node16      Unknown   NoSchedule
  node17      Unknown   NoSchedule
  node2       True      NoSchedule
  node3       True      NoSchedule
  node4       True
  node5       True      NoSchedule
  node6       True
  node7       Unknown   NoSchedule
  node8       True
  node9       True
```

- list all status
  ```bash
  $ kubectl get nodes -o jsonpath="{range .items[*]} {\"\n\"} {@.metadata.name} :{\"\n\"} {\"\t\"}{range @.status.conditions[*]}{@.type}={@.status} {\"\n\t\"} {end}{end}"

  node1 :
    ReadonlyFilesystem=False
    KernelDeadlock=False
    OutOfDisk=False
    MemoryPressure=False
    DiskPressure=False
    PIDPressure=False
    Ready=True

  node2 :
    ReadonlyFilesystem=False
    KernelDeadlock=False
    OutOfDisk=Unknown
    MemoryPressure=Unknown
    DiskPressure=Unknown
    PIDPressure=False
    Ready=Unknown

  node4 :
    OutOfDisk=Unknown
    MemoryPressure=Unknown
    DiskPressure=Unknown
    PIDPressure=False
    Ready=Unknown

  node-vm1 :
    OutOfDisk=False
    MemoryPressure=False
    DiskPressure=False
    PIDPressure=False
    Ready=True
  ```

## list node with label
```bash
$ kubectl get node -l <LABEL>=<value>
```

### [list node with multiple labels](https://stackoverflow.com/a/68479227/2940319)

> [!TIP|label:tips:]
> - [* LIST and WATCH filtering](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/#list-and-watch-filtering)

```bash
$ kubectl get node --selector <LABEL>=<value>,<LABEL>=<value>

# or
$ kubectl get node -l '<LABEL> in (<value>), <LABEL> in (<value>)'

# or for same label, different values
$ kubectl get node -l '<LABEL> in (<value_1>, <value_2>)'
# i.e.:
$ kubectl get pods -l 'environment in (production, qa)'

# or `notin`
$ kubectl get node -l '<LABEL> notin (<value>)'
```

### update label of node
```bash
$ kubectl label node <name> <LABEL>=<value> [--overwrite]
```

## show
### show with labels
```bash
$ kubectl get node --show-labels
```

### show particular labels
- `--label-columns`
  ```bash
  $ kubectl get node --label-columns <label-name>

  # or
  $ kubectl get nodes --selector node-role.kubernetes.io/worker=worker \
            --label-columns label-1 \
            --label-columns label-2 \
            --label-columns server \
            --label-columns distro
  NAME     STATUS   ROLES    AGE    VERSION   LABEL-1   LABEL-2   SERVER    DISTRO
  node-1   Ready    worker   197d   v1.28.8   true                release   ubuntu
  node-2   Ready    worker   202d   v1.28.8   true      true      release   ubuntu
  node-3   Ready    worker   202d   v1.28.8   true                devel     ubuntu
  ```

  - e.g.:
    ```bash
    $ kubectl get nodes --label-columns jenkins
    NAME       STATUS    ROLES    AGE     VERSION   JENKINS
    node-01    Ready     worker   545d    v1.12.3
    node-02    Ready     worker   597d    v1.12.3
    node-03    Ready     worker   217d    v1.12.3
    node-04    Ready     worker   52d     v1.12.3
    node-05    Ready     worker   589d    v1.12.3
    node-06    Ready     master   2y33d   v1.12.3   controller
    node-07    Ready     master   589d    v1.12.3
    node-08    Ready     worker   535d    v1.12.3
    ```

- with multiple label-columns
  ```bash
  $ kubectl get nodes --selector node-role.kubernetes.io/worker=worker  \
                      --label-columns kubernetes.io/os \
                      --label-columns kubernetes.io/arch \
                      --label-columns devops/jenkins |
            grep -v -E 'SchedulingDisabled|NotReady'

  NAME       STATUS   STATUS    ROLES    VERSION   OS      ARCH    JENKINS
  node-01    Ready    Ready     worker   v1.19.6   linux   amd64
  node-02    Ready    Ready     worker   v1.19.6   linux   amd64
  node-03    Ready    Ready     worker   v1.19.6   linux   amd64   controller
  node-04    Ready    Ready     worker   v1.19.6   linux   amd64
  node-05    Ready    Ready     worker   v1.19.6   linux   amd64
  node-06    Ready    Ready     master   v1.19.6   linux   amd64
  node-07    Ready    Ready     master   v1.19.6   linux   amd64
  node-08    Ready    Ready     worker   v1.19.6   linux   amd64
  ```

- `-l`
  ```bash
  $ kubectl get node --show-labels -l node -role.kubernetes.io/master
  ```

### show with particular columns
```bash
$ kubectl get node -o custom-columns=NAME:.metadata.name,VER:.status.nodeInfo.kubeletVersion
NAME          VER
k8s-node01    v1.12.3
k8s-node02    v1.12.3
k8s-node03    v1.12.3
...
```

### show only scheduled nodes
```bash
$ kubectl get node \
          --output 'jsonpath={range $.items[*]}{.metadata.name} {.spec.taints[*].effect}{"\n"}{end}' |
          awk '!/NoSchedule/{print $1}'
```

### show common/diff images between nodes
- common
  ```bash
  $ comm -1 -2 \
         <(kubectl get node node-01 -o json | jq -re '.status.images[] | select(.names[1]) | .names[1]' | sort) \
         <(kubectl get node node-02 -o json | jq -re '.status.images[] | select(.names[1]) | .names[1]' | sort)
  ```

- diff

  > [!NOTE|label:references:]
  > - [iMarslo: directory diff](../../cheatsheet/good.html#directory-diff)

  ```bash
  $ diff --suppress-common-lines \
         --side-by-side \
         <(kubectl get node node-01 -o json | jq -re '.status.images[] | select(.names[1]) | .names[1]' | sort) \
         <(kubectl get node node-02 -o json | jq -re '.status.images[] | select(.names[1]) | .names[1]' | sort)
  ```

### show with IP address
```bash
$ kubectl get nodes -o custom-columns='NAME:.metadata.name,HOSTNAME:.metadata.labels.kubernetes\.io/hostname,INTERNAL-IP:.status.addresses[?(@.type=="InternalIP")].address'
# NAME            HOSTNAME        INTERNAL-IP
# node-1          node-1          192.168.1.236
# node-2          node-2          192.168.1.63
# node-3          node-3          192.168.1.200

# or
$ kubectl get nodes \
          -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.addresses[?(@.type=="InternalIP")].address}{"\t"}{.status.addresses[?(@.type=="Hostname")].address}{"\n"}{end}' |
  column -t
# node-1  192.168.1.236  node-1
# node-2  192.168.1.63   node-2
# node-3  192.168.1.200  node-3

# or
$ kubectl get nodes \
          -o jsonpath='{range .items[*]} {.metadata.name} {"\t"} {.status.addresses[].address} {"\n"} {end}' |
  sort -k1 -V |
  column -t
# node-1  192.168.1.236
# node-2  192.168.1.63
# node-3  192.168.1.200
```

## delete node

> [!NOTE|label:references:]
> - [How to gracefully remove a node from Kubernetes?](https://stackoverflow.com/a/54220808/2940319)
> - [kubectl_drain.svg](https://kubernetes.io/images/docs/kubectl_drain.svg)

```bash
# get info
$ kubectl get nodes

$ kubectl cordon <NODE_NAME>

$ kubectl drain <NODE_NAME>
# or
$ kubectl drain <NODE_NAME> --ignore-daemonsets --delete-local-data

$ kubectl delete node <NODE_NAME>
```

### re-join

- in kubernetes controller
  ```bash
  # drain node
  $ kubectl drain <NODE_NAME> --ignore-daemonsets --delete-emptydir-data

  # delete node
  $ kubectl delete node <NODE_NAME>

  # get join command
  $ sudo kubeadm token create --print-join-command
  ```

- in server
  ```bash
  # stop kubelet
  $ sudo systemctl stop kubelet

  # cleanup legacy data
  $ sudo rm -rf /etc/cni/net.d/*
  $ sudo rm -rf /var/lib/cni/*
  $ sudo rm -rf /var/lib/kubelet/*
  $ sudo rm -rf /etc/kubernetes/*

  # OPTIONAL - cleanup iptables / flannel
  $ sudo ip link del flannel.1 2>/dev/null || true
  $ sudo ip link del cni0 2>/dev/null || true

  # re-join
  $ sudo kubeadm join ...
  ```

## label
### cleanup label
```bash
$ kubectl label node <NODE_NAME> <LABEL>-
```
- example
  ```bash
  $ kubectl get node -l jenkins.master
  k8s-node01    Ready    worker   1d     v1.12.3
  k8s-node02    Ready    worker   1d     v1.12.3
  k8s-node03    Ready    worker   1d     v1.12.3
  $ kubectl label node master-01 jenkins.master-
  $ kubectl get node -l jenkins.master
  k8s-node02    Ready    worker   1d     v1.12.3
  k8s-node03    Ready    worker   1d     v1.12.3
  ```

### copy label

> [!NOTE|label:references:]
> list labels :
> ```bash
> $ kubectl get node <NODE_NAME> -o json | jq -r '.metadata.labels'
> ```

- list labels
  ```bash
  # get all labels
  $ kubectl get node "${OLD}" -o json |
    jq -r '
      .metadata.labels
      | to_entries
      | map(select(.key != "kubernetes.io/hostname"))
      | .[]
      | "\(.key)=\(.value)"
    '

  # get labels without default labels
  $ kubectl get node "${OLD}" -o json |
    jq -r '
      .metadata.labels
      | to_entries
      | map(select(
          (.key | test("^(kubernetes\\.io/|k8s\\.io/|beta\\.kubernetes\\.io/|node\\.kubernetes\\.io/|topology\\.kubernetes\\.io/)") | not)
        ))
      | .[]
      | "\(.key)=\(.value)"
    '
  ```

- copy labels
  ```bash
  $ OLD="node-01"
  $ NEW="node-02"

  # -- without default labels --
  $ kubectl get node "${OLD}" -o json |
    jq -r '
      .metadata.labels
      | to_entries
      | map(select(
          (.key | test("^(kubernetes\\.io/|k8s\\.io/|beta\\.kubernetes\\.io/|node-role\\.kubernetes\\.io/|node\\.kubernetes\\.io/|topology\\.kubernetes\\.io/)") | not)
        ))
      | .[]
      | "\(.key)=\(.value)"
    ' \
    | xargs -r -n100 kubectl label node "${NEW}" --overwrite

  # -- or using whitelist --
  $ kubectl get node "${OLD}" -o json |
    jq -r '
      .metadata.labels
      | to_entries
      | map(select(
          (.key | test("^(team/|env/|role/|owner/)"))
        ))
      | .[]
      | "\(.key)=\(.value)"
    ' \
    | xargs -r -n100 kubectl label node "${NEW}" --overwrite
  ```

## sort
### sort via kubelet version
```bash
$ kubectl get node --sort-by={.status.nodeInfo.kubeletVersion}
```
- or
  ```bash
  $ kubectl get nodes --sort-by={.metadata.labels."kubernetes\.io\/role"}
  ```

## troubleshooting

### swap partition is still active even after commenting out fstab

> [!NOTE|label:status:]
> the swap line in `/etc/fstab` is **already commented out**, yet `/proc/swaps` still shows `/dev/sda3` as an active swap
> ```bash
> $ command grep -v '^#' /etc/fstab | command grep -i swap
> ```
> **Root cause**: `systemd-gpt-auto-generator` activates the swap partition automatically based on its **GPT partition-type GUID**, **bypassing fstab entirely**.

```bash
# ——— check node status ———
$ systemctl list-unit-files --type=swap
UNIT FILE     STATE     VENDOR PRESET
dev-sda3.swap generated enabled

1 unit files listed.

$ systemctl list-units --type=swap --all
  UNIT                                                                                          LOAD   ACTIVE SUB    DESCRIPTION                                                                  >
  dev-disk-by\x2did-scsi\x2d362cea7f0bc4ad7002896f96781601eda\x2dpart3.swap                     loaded active active /dev/disk/by-id/scsi-362cea7f0bc4ad7002896f96781601eda-part3                 >
  dev-disk-by\x2did-scsi\x2dSDELL_PERC_H740P_Adp_00da1e608167f9962800d74abcf0a7ce\x2dpart3.swap loaded active active /dev/disk/by-id/scsi-SDELL_PERC_H740P_Adp_00da1e608167f9962800d74abcf0a7ce-pa>
  dev-disk-by\x2did-wwn\x2d0x62cea7f0bc4ad7002896f96781601eda\x2dpart3.swap                     loaded active active /dev/disk/by-id/wwn-0x62cea7f0bc4ad7002896f96781601eda-part3                 >
  dev-disk-by\x2dpartuuid-511f20b9\x2d22f1\x2d4bdd\x2d8914\x2d3b343319382e.swap                 loaded active active /dev/disk/by-partuuid/511f20b9-22f1-4bdd-8914-3b343319382e                   >
  dev-disk-by\x2dpath-pci\x2d0000:af:00.0\x2dscsi\x2d0:2:0:0\x2dpart3.swap                      loaded active active /dev/disk/by-path/pci-0000:af:00.0-scsi-0:2:0:0-part3                        >
  dev-disk-by\x2duuid-a2af5388\x2d74c8\x2d4d20\x2db8e0\x2dd0644b1d7d80.swap                     loaded active active /dev/disk/by-uuid/a2af5388-74c8-4d20-b8e0-d0644b1d7d80                       >
  dev-sda3.swap                                                                                 loaded active active Swap Partition                                                               >

LOAD   = Reflects whether the unit definition was properly loaded.
ACTIVE = The high-level unit activation state, i.e. generalization of SUB.
SUB    = The low-level unit activation state, values depend on unit type.

7 loaded units listed.
To show all installed unit files use 'systemctl list-unit-files'.

$ command cat /proc/swaps
Filename        Type    Size  Used  Priority
/dev/sda3                               partition 31250428  0 -2

$ free -h
              total        used        free      shared  buff/cache   available
Mem:          187Gi       2.7Gi       170Gi       2.0Mi        13Gi       183Gi
Swap:          29Gi          0B        29Gi
```

```bash
# ——— solution ———
# disable swap manually
$ sudo swapoff -a

# disable swap permanently
$ sudo systemctl mask dev-sda3.swap
Created symlink /etc/systemd/system/dev-sda3.swap → /dev/null.
# -- or --
$ systemctl list-unit-files --type=swap --no-legend --plain | awk '{print $1}' | xargs -r sudo systemctl mask
# -- or --
$ systemctl list-unit-files --type=swap --no-legend --plain | awk '"masked" != $2 {print $1}' | xargs -r sudo systemctl mask
# -- or --
$ swapon --show=NAME --noheadings | xargs -r -I{} systemd-escape -p --suffix=swap {} | xargs -r sudo systemctl mask

$ sudo systemctl daemon-reload

# restart kubelet
$ sudo systemctl restart kubelet

# check status
$ systemctl is-enabled dev-sda3.swap
masked
$ sudo systemctl show dev-sda3.swap -p UnitFileState -p UnitFilePreset
UnitFileState=masked
UnitFilePreset=enabled
$ command cat /proc/swaps
Filename        Type    Size  Used  Priority
$ systemctl list-unit-files --type=swap
UNIT FILE     STATE  VENDOR PRESET
dev-sda3.swap masked enabled

1 unit files listed.
$ free -h
              total        used        free      shared  buff/cache   available
Mem:          187Gi       2.9Gi       170Gi       2.0Mi        14Gi       183Gi
Swap:            0B          0B          0B
```

```bash
# more
$ sudo blkid /dev/sda3
/dev/sda3: UUID="a2af5388-74c8-4d20-b8e0-d0644b1d7d80" TYPE="swap" PARTUUID="511f20b9-22f1-4bdd-8914-3b343319382e"

$ sudo wipefs -a /dev/sda3
/dev/sda3: 10 bytes were erased at offset 0x00000ff6 (swap): 53 57 41 50 53 50 41 43 45 32

$ sudo blkid /dev/sda3
/dev/sda3: PARTUUID="511f20b9-22f1-4bdd-8914-3b343319382e"
```
