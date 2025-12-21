- CLUSTER ARCHITECTURE
  - Overview of cluster architecture
  - Components of a cluster
    - Master node
    - Worker nodes
  - MASTER NODE FUNCTIONS
    - Scheduling
    - API server
    - Controller manager
    - etcd (key-value store)
  - WORKER NODE FUNCTIONS
        - Kubelet
        - Kube-proxy
        - Container runtime
        - PODS AND CONTAINERS
- DOCKER AND CONTAINERD
    - I the begninning K8s used Docker as the default container runtime.
    - and other container tools are there for container management.
    - K8s introduced CRI (Container Runtime Interface) to support multiple container runtimes.
    - CRI supports any container runtime that adheres OCI standards.(Open Container Initiative standards)
    - OCI has two main specifications:
        - OCI Image Specification
        - OCI Runtime Specification
    - So at that time Docker hasnt adopted OCI standards fully.
    - So K8s community decided to deprecate Docker as a container runtime in favor of containerd and CRI-O.
    - but the good thing is Docker images are still compatible with containerd and CRI-O as they all follow OCI image standards.
    - contairnerd is a separate container runtime that focuses on simplicity and performance. containerd come with cli tools called ctr and nerdctl for managing containers and images.
    - nerdctl is more user-friendly and docker-compatible cli tool.
    - crictl is another cli tool for managing containers and images in CRI-compatible runtimes.
      -here are soome examples of crictl commands:
        - crictl ps : list running containers
        - crictl images : list images
        - crictl pull <image> : pull an image
        - crictl run <image> : run a container from an image
- ETCD
    - etcd is a distributed key-value store that is used by Kubernetes to store all cluster data.
    - it is a critical component of the Kubernetes control plane.
    - etcd is designed to be highly available and fault-tolerant.
    - it uses the Raft consensus algorithm to ensure data consistency across multiple nodes.
    - etcd stores configuration data, state information, and metadata about the cluster.
    - it provides a reliable way for the Kubernetes control plane to access and update cluster data.
    - etcd can be accessed using its API or command-line tools like etcdctl.
    - etcd runs on ports 2379 (client communication) and 2380 (peer communication).
    - install etcd using package manager or download binary from etcd releases page.
    - basic etcdctl commands:
        - etcdctl member list : list etcd cluster members
        - etcdctl put <key> <value> : store a key-value pair
        - etcdctl get <key> : retrieve the value for a key
        - etcdctl del <key> : delete a key-value pair
- KUBERNETES API SERVER
    - The Kubernetes API server is a central component of the Kubernetes control plane.
    - It authenticates and validates API requests, returning the appropriate responses, updating the cluster state inside etcd, and notifying other components like kube-scheduler and kubelet.
    we can install the API server using package managers or download the binary from Kubernetes releases page.
- KUBE-CONTROL-MANAGER
    - The kube-controller-manager is a core component of the Kubernetes control plane that runs various controllers to manage the state of the cluster. it continually monitors the cluster state and makes necessary adjustments to ensure that the desired state matches the actual state.
    - Some of the key controllers managed by the kube-controller-manager include:
        - Node Controller: Monitors the health of nodes and takes action when nodes become unreachable.
        - Replication Controller: Ensures that the desired number of pod replicas are running at all times.
        - Endpoints Controller: Manages the endpoints for services, ensuring that they point to the correct pods.
        - Service Account & Token Controllers: Create default service accounts and tokens for new namespaces.
        - It does that all thrrough kube-api-server.
        eg: node controller takes the health of nodes in every 5 seconds from kube-api-server and if a node is unresponsive for more than 40 seconds it marks it as NotReady and after 5 minutes it evicts all pods from that node to maintain the desired state of the cluster.
        same way replication controllers, job controllers,
        service account controllers all work by continuously monitoring the cluster state via the kube-api-server and making adjustments as needed.
        test on kind cluster:
        kubectl -n kube-system get pod kube-controller-manager-2-worker-1-master-control-plane -o yaml | less
    
    - The kube-controller-manager can be installed using package managers or by downloading the binary from the Kubernetes releases page.
- KUBE-SCHEDULER
    - The kube-scheduler is a core component of the Kubernetes control plane that is responsible for
    assigning pods to nodes in the cluster. It ensures that pods are scheduled onto nodes based on resource availability, constraints, and policies.
    - The scheduling process involves two main steps: filtering and scoring.
        - Filtering: The scheduler filters out nodes that do not meet the pod's requirements, such
        as resource requests, node selectors, and taints/tolerations.
        - Scoring: The scheduler scores the remaining nodes based on various criteria, such as resource utilization, affinity/anti-affinity rules, and custom policies. The node with the highest score is selected for pod placement.
    - The kube-scheduler communicates with the kube-api-server to retrieve information about pods and nodes, and to update the pod's status once it has been scheduled.
    - The kube-scheduler can be installed using package managers or by downloading the binary from the
    Kubernetes releases page.
- KUBELET
    - The kubelet is an essential component of the Kubernetes architecture that runs on each worker node in the cluster. It is responsible for managing the lifecycle of pods and containers on the node.
    - The kubelet communicates with the Kubernetes API server to receive pod specifications and report the status of pods running on the node.
    - It ensures that the containers specified in the pod definitions are running and healthy. If a container fails or stops, the kubelet will attempt to restart it based on the pod's restart policy.
    - The kubelet also monitors resource usage on the node, such as CPU and memory, and reports this information back to the API server for scheduling decisions.
    - Additionally, the kubelet interacts with the container runtime (such as containerd or CRI-O) to manage container creation, deletion, and execution.
    - The kubelet can be installed using package managers or by downloading the binary from the Kubernetes releases page.
- KUBE-PROXY
    - The kube-proxy is a network component that runs on each worker node in a Kubernetes
    cluster. It is responsible for maintaining network rules on the nodes, allowing communication to and from pods.
    - The kube-proxy uses various methods to manage network traffic, including:
        - iptables: A Linux kernel firewall that allows the kube-proxy to create rules for routing traffic to pods.
        - IPVS (IP Virtual Server): A more advanced load balancing method that provides better performance and scalability compared to iptables.
    The kube-proxy can be installed using package managers or by downloading the binary from the Kubernetes releases page.
- PODS AND CONTAINERS
    - A Pod is the smallest and simplest unit in the Kubernetes object model that you can create or deploy. A Pod represents a single instance of a running process in your cluster and can contain one or more containers.
    - Containers within a Pod share the same network namespace, meaning they can communicate with each other using localhost. They also share storage volumes, allowing them to access shared data.
    - Pods are ephemeral by nature; they can be created, destroyed, and recreated as needed. When a Pod is deleted, its containers are also terminated.
    - Pods are typically managed by higher-level Kubernetes objects such as Deployments, StatefulSets, or DaemonSets, which handle scaling, updates, and lifecycle management.
    - Containers within a Pod are usually created using container runtimes like containerd or CRI-O, which adhere to the Open Container Initiative (OCI) standards for container images and runtimes.
    - PODS WITH YAML EXAMPLE
    ```yaml
    apiVersion: v1
    kind: Pod
    metadata:
        name: my-pod
        labels:
            app: my-app
            type: frontend
    spec:
        containers:
            - name: my-container
              image: nginx:latest
              ports:
            - containerPort: 80
    ```
    ```yaml
    kubectl run my-pod --image=nginx:latest --port=80 --labels="app=my-app,type=frontend"
    kubectl run nginx --image=nginx
    kubectl run nginx-pod --image --dry-run=client -o yaml > nginx-pod.yaml
    kubectl edit pod nginx-pod
    ```
    - In this example, we define a Pod named "my-pod" that contains a single container running the Nginx web server. The container listens on port 80.
    - Inside labels we can define key-value pairs to organize and select the Pod.
    - To create the Pod, save the YAML to a file named pod.yaml and run the following command:
    ```yaml
    kubectl apply -f pod.yaml
    kubectl describe pod <pod-name>
    kubectl get pods
    ```
- REPLICATION CONTROLLER VS REPLICA SET
    - Replication Controller and Replica Set are both Kubernetes objects used to ensure that a specified number of pod replicas are running at any given time. However, there are some key differences between the two:
        - API Version: Replication Controller is part of the older API version (v1), while Replica Set is part of the newer API version (apps/v1).
        - Selector Support: Replica Set supports set-based label selectors, allowing for more flexible and complex selection criteria for pods. Replication Controller only supports equality-based selectors.
        - Adoption by Deployments: Replica Sets are primarily used by Deployments to manage pod scaling and updates, while Replication Controllers are not directly used by Deployments.
    - Due to these differences, Replica Sets are generally preferred over Replication Controllers in modern Kubernetes deployments. However, both objects serve the same fundamental purpose of maintaining the desired number of pod replicas in a cluster.
    ```yaml
    # Replication Controller Example
    apiVersion: v1
    kind: ReplicationController
    metadata:
        name: my-rc
    spec:
      template:
        metadata:
          name: my-pod-rc
          labels:
            app: my-app
        spec:
                containers:
                    - name: my-container
                        image: nginx:latest
                        ports:
                            - containerPort: 80
    ```
    ```yaml
    # Replica Set Example
    apiVersion: apps/v1
    kind: ReplicaSet
    metadata:
        name: my-rs
    spec:
        replicas: 3
        selector:
            matchLabels:
                app: my-app
        template:
            metadata:
                labels:
                    app: my-app
            spec:
                containers:
                    - name: my-container
                      image: nginx:latest
                        ports:
                            - containerPort: 80
    ```
    ```
    kubectl apply -f replication-controller.yaml
    kubectl apply -f replica-set.yaml
    kubectl get rc
    kubectl get rs
    kubectl describe rc my-rc
    kubectl describe rs my-rs
    kubectl scale rc my-rc --replicas=5
    ```
- Deployments
    - A Deployment is a higher-level Kubernetes object that manages a set of replica pods. It provides declarative updates for pods and replica sets, allowing you to easily scale, update, and rollback your applications.
    lets suppose we have 10 pods running on version 1.0 of our application and we want to update them to version 2.0 without any downtime. We can create a Deployment that specifies the desired state of our application, including the new version of the container image. The Deployment will then create a new Replica Set with the updated pods and gradually replace the old pods with the new ones, ensuring that there is always a minimum number of available pods during the update process.
    - Deployments use Replica Sets to manage the desired number of pod replicas.
    ```yaml
    apiVersion: apps/v1
    kind: Deployment
    metadata:
        name: my-deployment
        labels:
            app: my-app
    spec:
        replicas: 3
        selector:
            matchLabels:
                app: my-app
        template:
            metadata:
                labels:
                    app: my-app
            spec:           
                containers:
                    - name: my-container
                      image: nginx:latest
                      ports:
                          - containerPort: 80
    ```
- Services 
    - A Service is an abstraction that defines a logical set of pods and a policy by which to access them. Services enable communication between different components of an application, as well as external access to the application.
    - Services provide stable IP addresses and DNS names for pods, allowing clients to connect to them without needing to know their individual IP addresses.
    - On serivce only the port of the pod is called targetPort, and the port on which service is exposed is called port.
    - Serivce has its own ip inside the cluster and that ip is called clusterIP of the service.
    - NodePort range is on between 30000 - 32767.
    - There are several types of Services in Kubernetes:
        - NodePort: Exposes the Service on each node's IP at a static port. This type allows external access to the Service. (in which service maps the port on 
         node to the port on the pod)
        - ClusterIP: The default type, which exposes the Service on a cluster-internal IP. This type is only accessible within the cluster. eg: when pod1 wants to communicate with pod2 it uses clusterIP of the service to access pod2. 
        - LoadBalancer: Creates an external load balancer that routes traffic to the Service. This type is typically used in cloud environments.
        - ExternalName: Maps the Service to an external DNS name, allowing access to services outside the cluster.
    ```yaml 
    apiVersion: v1
    kind: Service
    metadata:
        name: my-service
    spec:
        selector:
            app: my-app
        ports:
            - protocol: TCP
                port: 80
                targetPort: 80
        type: NodePort
    ```
    ```yaml
    kubectl apply -f service.yaml
    kubectl get svc
    kubectl describe svc my-service
    ```
    ```yaml
    # Example of accessing a clusterIP service from a pod to another pod
    apiVersion: v1
    kind: Service
    metadata:
        name: myapp-service-clusterip
    spec:
        type: ClusterIP
        selector:
            app: myapp
        ports:
            - protocol: TCP
                port: 80
                targetPort: 80
    ```
    ```yaml
    kubectl apply -f myapp-service-clusterip.yaml
    kubectl get svc myapp-service-clusterip
    k exec -it my-simple-pod -- curl http://10.109.83.241:80
    ```
    ```yaml
    apiVersion: v1
    kind: Service
    metadata:
        name: myapp-service-loadbalancer
    spec:
        type: LoadBalancer
        selector:
            app: myapp
        ports:
            - protocol: TCP
                port: 80
                targetPort: 80
    ```
    ```yaml
    kubectl apply -f myapp-service-loadbalancer.yaml
    kubectl get svc myapp-service-loadbalancer
    minikube service myapp-service-loadbalancer
    minikube service myapp-service-loadbalancer --url
    kubectl exec -it my-simple-pod -- curl http://<external-ip>:80
    kubectl describe svc myapp-service-loadbalancer
    ```
- Namespaces
    - Namespaces are a way to divide cluster resources between multiple users (via resource quota).
    - Namespaces provide a scope for names. Names of resources need to be unique within a namespace, but not across namespaces.
    - Namespaces are intended for use in environments with many users spread across multiple teams, or projects.
    - You can use namespaces to:
        - Organize cluster resources between multiple users.
        - Provide a scope for names.
        - Apply resource quotas to limit resource consumption per namespace.
    - By default, Kubernetes creates three namespaces:
        - default: The default namespace for objects with no other namespace.
        - kube-system: The namespace for objects created by the Kubernetes system.
        - kube-public: A special namespace that is readable by all users (including those not authenticated). This namespace is mostly reserved for cluster usage, in case that some resources should be visible and readable publicly throughout the cluster.
        suppose we have two namespaces: "dev" and "prod".if ns dev wants to communicate with ns prod it cant do that directly. it has to go through the default namespace or use services with these commands:
        ```yaml
        kubectl get pods --namespace=dev
        kubectl get pods --namespace=prod
        kubectl run my-pod --image=nginx --namespace=dev
        kubectl run my-pod --image=nginx --namespace=prod
        kubectl exec -it my-pod --namespace=dev -- curl my-service.prod.svc.cluster.local
        ```
    ```yaml
    kubectl get namespaces
    kubectl create namespace my-namespace
    kubectl get namespaces
    kubectl delete namespace my-namespace
    kubectl config set-context $(kubectl config current-context) --namespace=dev
    kubectl get pods --all-namespaces
    ```
    - Resource Quotas can be applied to namespaces to limit resource consumption.
    ```yaml
    apiVersion: v1
    kind: ResourceQuota
    metadata:
        name: my-quota
        namespace: dev
    spec:
        hard:
            pods: "10"
            requests.cpu: "4"
            requests.memory: 8Gi
            limits.cpu: "8"
            limits.memory: 16Gi
    ```
    ```yaml
    kubectl apply -f resource-quota.yaml
    kubectl get resourcequota -n dev
    kubectl describe resourcequota my-quota -n dev
    ```
- IMPERATIVE VS DECLARATIVE MANAGEMENT
    - Imperative management involves executing commands directly to create, update, or delete resources in a Kubernetes cluster. This approach is often used for quick tasks or one-off operations.
    - Declarative management involves defining the desired state of resources using configuration files (usually in YAML or JSON format) and applying those configurations to the cluster. Kubernetes then works to ensure that the actual state matches the desired state.
    - Example of Imperative command:
    ```yaml
    kubectl run my-pod --image=nginx
    kubectl scale deployment my-deployment --replicas=5
    kubectl delete pod my-pod
    ```
    - Example of Declarative configuration:
    ```yaml
    apiVersion: v1
    kind: Pod
    metadata:
        name: my-pod
    spec:
        containers:
            - name: my-container
              image: nginx
    ```
    ```yaml
    kubectl apply -f pod.yaml
    kubectl get pods
    kubectl delete -f pod.yaml
    ```
- LABELS AND SELECTORS
    - Labels are key-value pairs that are attached to Kubernetes objects, such as pods, services, and deployments. They are used to organize and select subsets of objects based on specific criteria.
    - Selectors are used to filter and identify objects based on their labels. There are two types of selectors: equality-based selectors and set-based selectors.
    - Equality-based selectors allow you to select objects that have a specific label key and value. For example, you can select all pods with the label "app=frontend".
    - Set-based selectors allow you to select objects based on a set of label values. For example, you can select all pods with the label "env" in the set {"dev", "staging"}.
    - Labels and selectors are commonly used in Kubernetes for various purposes, such as:
        - Organizing resources: You can use labels to categorize resources based on their purpose, environment, or team ownership.
        - Service discovery: Services use label selectors to identify the pods they should route traffic to.
        - Deployment management: Deployments use label selectors to manage the pods they create and update.
    ```yaml
    apiVersion: v1
    kind: Pod
    metadata:
        name: my-pod
        labels:
            app: my-app
            env: dev
    spec:
        containers:
            - name: my-container
              image: nginx
    ```
    ```yaml
    kubectl get pods -l app=my-app
    kubectl get pods -l env in (dev, staging)
    kubectl get pods --selector='app=my-app,env=dev'
    kubectl get pods --selector env=dev --no-headers | wc -l 
    kubectl get pods --selector env=dev,tier=frontend,bu=finance
    ```