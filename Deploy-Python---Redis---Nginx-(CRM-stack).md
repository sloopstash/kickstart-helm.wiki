## Modify hosts
### Windows
```bash
# Modify hosts configuration.
$ notepad C:\Windows\System32\drivers\etc\hosts
```

```text
192.168.101.61  app.crm.sloopstash.stg app-static.crm.sloopstash.stg
192.168.101.61  app.crm.sloopstash.qaa app-static.crm.sloopstash.qaa
192.168.101.61  app.crm.sloopstash.qab app-static.crm.sloopstash.qab
```

### Mac and Linux
```bash
# Modify hosts configuration.
$ sudo nano /etc/hosts
```

```text
192.168.101.61  app.crm.sloopstash.stg app-static.crm.sloopstash.stg
192.168.101.61  app.crm.sloopstash.qaa app-static.crm.sloopstash.qaa
192.168.101.61  app.crm.sloopstash.qab app-static.crm.sloopstash.qab
```


## Configure environment variables
### Supported environment variables
```ini
# Allowed values for $ENVIRONMENT variable.
* stg
* qaa
* qab

# Available files containing environment variables.
* STG.env
* QAA.env
* QAB.env
```

### Set environment variables
```bash
# Store environment variables.
$ export ENVIRONMENT=stg

# Switch to Helm starter-kit directory.
$ cd /opt/kickstart-helm

```


## Bootstrap CRM stack environment
### Kubernetes
```bash
# Switch to Helm starter-kit directory.
$ cd /opt/kickstart-helm

# Add labels to Kubernetes node.
$ kubectl label nodes sloopstash-k8s-mtr-1 type=on-premise provider=host service=virtualbox region=local availability_zone=local-a
$ kubectl label nodes sloopstash-k8s-wkr-1 type=on-premise provider=host service=virtualbox region=local availability_zone=local-b node-role.kubernetes.io/worker=worker
$ kubectl label nodes sloopstash-k8s-wkr-2 type=on-premise provider=host service=virtualbox region=local availability_zone=local-c node-role.kubernetes.io/worker=worker

# Create Kubernetes namespace.
$ kubectl create namespace sloopstash-${ENVIRONMENT}-crm

# Create directories for Kubernetes persistent-volumes on worker nodes.
$ sudo mkdir -p /mnt/sloopstash/${ENVIRONMENT}/crm/redis/0/data
$ sudo mkdir -p /mnt/sloopstash/${ENVIRONMENT}/crm/redis/0/log
$ sudo mkdir -p /mnt/sloopstash/${ENVIRONMENT}/crm/app/log
$ sudo mkdir -p /mnt/sloopstash/${ENVIRONMENT}/crm/nginx/log
$ sudo chmod -R ugo+rwx /mnt/sloopstash

# Run CRM application using Helm.
$ helm install sloopstash-crm-v1 chart/crm -f chart/crm/var/${ENVIRONMENT}.yml -n sloopstash-${ENVIRONMENT}-crm
```

- STG environment: [http://app.crm.sloopstash.stg:30001/dashboard](http://app.crm.sloopstash.stg:30001/dashboard)
- QAA environment: [http://app.crm.sloopstash.qaa:30002/dashboard](http://app.crm.sloopstash.qaa:30002/dashboard)
- QAB environment: [http://app.crm.sloopstash.qab:30003/dashboard](http://app.crm.sloopstash.qab:30003/dashboard)

# Manage CRM stack environments
### Helm
```bash
# Switch to Helm starter-kit directory.
$ cd /opt/kickstart-helm

# List resources under Kubernetes namespace.
$ kubectl get pvc,cm,sts,deploy,rs,ds,po,svc,ep,ing -o wide -n sloopstash-${ENVIRONMENT}-crm

# Uninstall CRM application using Helm.
$ helm uninstall sloopstash-crm-v1 -n sloopstash-${ENVIRONMENT}-crm

# Delete Kubernetes namespace.
$ kubectl delete namespace sloopstash-${ENVIRONMENT}-crm

```
