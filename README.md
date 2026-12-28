# Deploying NGINX on Azure Kubernetes Service

Hands-on Azure laboratory demonstrating Azure Kubernetes Service (AKS) fundamentals: reviewing a running AKS cluster and its node pool and networking configuration in the Azure portal, deploying an NGINX workload with a Kubernetes Deployment YAML manifest, exposing it externally with a LoadBalancer Service YAML manifest, and validating the application through its public IP address and the deployment and pod status in the portal.

---

## 1. Architecture & Provisioned Resources

### Core Infrastructure Topology

| Resource Type | Resource Name | Specification / Tier | Region / Location |
| :--- | :--- | :--- | :--- |
| **AKS Cluster** | `mykube` | Kubernetes 1.36.6, Base SKU, Free pricing tier, system-assigned managed identity | Central US |
| **Node Pool** | `agentpool` | System mode, 2 nodes, autoscaling 2 to 5, `Standard_D2as_v4`, Ubuntu Linux, VirtualMachineScaleSets | Central US |
| **NGINX Deployment** | `nginx` | 1 replica, image `nginx:1.15.2`, container port 80, `default` namespace | AKS cluster |
| **LoadBalancer Service** | `service` | Type LoadBalancer, port 80 to target port 80, selector `app=nginx` | AKS cluster |
| **Resource Group** | Lab resource group (name not shown in the screenshots) | 1 succeeded deployment, containing the `mykube` Kubernetes service | East US (resource in Central US) |

### Cluster Configuration

| Setting | Value |
| :--- | :--- |
| Cluster name | `mykube` |
| Power state | Running |
| Cluster operation status | Succeeded |
| Kubernetes version | 1.36.6 |
| API server address | `mykube-dns-69j2z0ho.hcp.centralus.azmk8s.io` |
| SKU / pricing tier | Base / Free |
| Network configuration | Azure CNI Overlay |
| Pod CIDR | `10.244.0.0/16` |
| Service CIDR | `10.0.0.0/16` |
| DNS service IP | `10.0.0.10` |
| Load balancer SKU | Standard |
| Network policy | None |
| Private cluster | Disabled |
| Kubernetes RBAC | Enabled |
| Node pool OS disk | 128 GB managed disk |
| Maximum pods per node | 110 |
| Node image | `AKSUbuntu-2404gen2containerd-202612.17.0` |

The exported Azure Resource Manager template for the cluster is included in this repository as [`template.json`](template.json).

---

## 2. Step-by-Step Implementation

### Step 1: Review the AKS Cluster

Opened the `mykube` Kubernetes service in the Azure portal and reviewed the cluster essentials and properties. The cluster was in the Running power state with a Succeeded operation status in Central US, running Kubernetes version 1.36.6 on the Base SKU and Free pricing tier. The networking used Azure CNI Overlay with pod CIDR `10.244.0.0/16`, service CIDR `10.0.0.0/16` and DNS service IP `10.0.0.10`, and the cluster had 1 node pool. Encryption at rest used a platform-managed key and virtual node pools were not enabled.

![AKS Cluster Overview](images/01-aks-cluster-overview.png)

*The `mykube` AKS cluster overview showing Running state, Kubernetes 1.36.6, Base/Free tier and Azure CNI Overlay networking in Central US.*

---

### Step 2: Deploy NGINX with a Deployment YAML Manifest

In the cluster Workloads section, applied a Kubernetes Deployment manifest using the portal Apply with YAML editor. The deployment is named `nginx`, runs 1 replica, selects pods with the `app: nginx` label, and runs the `nginx:1.15.2` container image exposing container port 80.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.15.2
          ports:
            - containerPort: 80
```

![NGINX Deployment YAML](images/02-nginx-deployment-yaml.png)

*Applying the NGINX Deployment manifest with 1 replica of the `nginx:1.15.2` image on container port 80.*

---

### Step 3: Expose NGINX with a LoadBalancer Service YAML Manifest

In Services, gateways and ingresses, applied a Kubernetes Service manifest using Apply with YAML. The service is named `service`, is of type LoadBalancer so Azure provisions a public IP address for it, listens on port 80, and selects the NGINX pods through the `app: nginx` label selector.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: service
spec:
  type: LoadBalancer
  ports:
    - port: 80
  selector:
    app: nginx
```

![NGINX Service YAML](images/03-nginx-service-yaml.png)

*Applying the LoadBalancer Service manifest on port 80 with the `app: nginx` selector.*

---

### Step 4: Verify the LoadBalancer Service and External IP

Opened the `service` overview in the `default` namespace. Azure had provisioned the load balancer with external IP `4.249.195.193`, cluster IP `10.0.97.48`, node port 32339, and port 80 (TCP) forwarding to target port 80 with endpoint `10.244.1.56:80`, confirming the service was connected to the NGINX pod.

![LoadBalancer Service Overview](images/04-loadbalancer-service-overview.png)

*The LoadBalancer service showing external IP `4.249.195.193`, cluster IP `10.0.97.48` and the pod endpoint on port 80.*

---

### Step 5: Test the Application in a Browser

Browsed to the service external IP address `4.249.195.193`. The default NGINX welcome page loaded, confirming the NGINX pod was reachable from the internet through the Azure load balancer.

![NGINX Welcome Page](images/05-nginx-welcome-page.png)

*The NGINX welcome page served through the LoadBalancer external IP address.*

---

### Step 6: Verify the Deployment and Pod Status

Opened the `nginx` deployment overview in Workloads. The deployment showed Ready 1/1 in the `default` namespace with a RollingUpdate strategy, 1 desired, 1 updated, 1 total, 1 available and 0 unavailable replicas, and 2 normal events with 0 warnings. The pod `nginx-55d99458f6-kvbh4` was Ready 1/1, Running, with 0 restarts on an `aks-agentpool` node.

![NGINX Deployment Overview](images/06-nginx-deployment-overview.png)

*The NGINX deployment Ready 1/1 with its pod Running and 0 restarts.*

---

### Step 7: Review the Resource Group

Reviewed the lab resource group, which showed 1 succeeded deployment and contained the `mykube` Kubernetes service in Central US, while the resource group itself was located in East US.

![Resource Group Resources](images/07-resource-group-resources.png)

*The resource group containing the `mykube` Kubernetes service in Central US with 1 succeeded deployment.*

---

## 3. Validation Summary

- The `mykube` AKS cluster was Running with a Succeeded operation status, Kubernetes 1.36.6, Base SKU and Free pricing tier in Central US.
- The `agentpool` system node pool ran 2 Ubuntu Linux nodes (`Standard_D2as_v4`) with autoscaling from 2 to 5 nodes, as recorded in the exported template.
- The NGINX Deployment manifest was applied with 1 replica of `nginx:1.15.2` on container port 80.
- The LoadBalancer Service manifest was applied and Azure provisioned external IP `4.249.195.193` forwarding port 80 to the NGINX pod endpoint `10.244.1.56:80`.
- Browsing to the external IP address loaded the NGINX welcome page.
- The deployment showed Ready 1/1 with 1 available and 0 unavailable replicas, 0 warning events, and the pod Running with 0 restarts.
- The resource group showed 1 succeeded deployment containing the `mykube` Kubernetes service.

---

## 4. Skills Demonstrated

- Azure Kubernetes Service cluster administration in the Azure portal
- AKS node pools, autoscaling and node configuration review
- Azure CNI Overlay networking, pod and service CIDR ranges and DNS service IP
- Kubernetes Deployment YAML manifests, replicas, labels and selectors
- Kubernetes LoadBalancer Service YAML manifests and external IP provisioning
- Container image deployment and container port configuration
- Workload validation using deployment readiness, pod status and events
- Application testing through a public load balancer IP address
- Azure Resource Manager template export
