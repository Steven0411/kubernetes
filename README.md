# Day 1

## Task 1: Research Kubernetes

* Why is kubernetes needed?
  * Kubernetes allows you to scale and failover for your application and provide deployment patterns
* Benefits?
  * Service discovery - kubernetes can expose a container using a DNS name or its own IP address
  * Load balancing - if traffic to a container is high kubernetes can distribute the network traffic so deployment is stable
  * Storage orchestration - allows you to automatically mount a storage sstem of your choice
  * Automated rollouts and rollbacks - you can describe the desired state for your deployment using kubernetes and it can change the state to the desired state at a controlled speed
  * Automatic bin packing - you give kubernetes nodes to run containerised tasks on and kubernetes can fit containers on the nodes to make best use of resources
  * Self-healing - automatically fixes containers that fail and replaces the ones that can't be fixed
  * Horizontal scaling - scale applications with a simple command or automatically
* Success stories
  * babylon 
  * booking.com
  * booz allen Hamilton
  * appdirect
  * Sourced from: https://kubernetes.io/case-studies/
* Kubernetes architecture
  * ![architecture](Images/architecture.PNG)
  * The control plane (master nodes) - holds the components that control the cluster along with data about the cluster's state and configuration
    * kube-apiserver - allows user to interact with the cluster through the API
    * kube-scheduler - considers the resource needs of a pod and health of the cluster, then it schedules the pod to an appropriate node.
    * kube-controller-manager - manages the controllers which run the cluster
    * etcd - stores configuration data and information about the state of the cluster
  * compute machines (worker nodes)
    * kubelet - tiny application that communicates with the control plane, makes sure container are running in a pod, executes the action when the control plane needs something to happen in a node
    * kube-proxy - handles network communications inside and outside the cluster
    * pods - represents a single instance of an application, made up of a container or series of container, can be connected to persistent storage to run stateful applications
    * container runtime engine - used to run the containers (docker is an example of a container runtime engine)
* The cluster setup
  * What is a cluster
    * a group of servers that work together to run and manage containerised applications
  * Master vs worker nodes
    * master nodes - control plane
    * worker nodes - compute machines
  * Pros and cons of using managed service vs launching your own
    * pros:
      * reduced maintenance
      * integrated ecosystem
      * faster time-to-market
    * cons:
      * vendor lock-in
      * hidden costs
      * limited control
  * Control plane vs data plane
    * control plane - makes all the decisions - master nodes
    * data plane - execute those decisions - worker nodes
* Kubernetes objects
  * Most common
    * pods, deployment objects, controllers
  * What does it mean a pod is ephemeral?
    * pods are disposable - it is deleted after it finishes execution
* How to mitigate security concerns with containers?
  * kubernetes lets you store and manage sensitive information. you can deploy and update secrets without exposing secrets in your stack configuration
* Maintained images
  * What are they?
    * pre-built virtual environments that are actively updated and patched by a developer, vendor or community.
  * Pros and cons of using maintained images for you base container images
    * pros:
      * out of the box security
      * reliability
      * faster setup
      * compliance
    * cons:
      * security bloat
      * larger image sizes
      * vendor lock in
      * unexpected changes

## Task 2: Get Kubernetes running using Docker Desktop 

1. on docker desktop in settings enable kubernetes
   * this may take a couple of minutes
2. run `kubectl get service` in a terminal to check its running

## Task 3: Create Nginx deployment only

1. create a kubernetes deployment for nginx named nginx-deployment.yml
2. run `kubectl create nginx-deployment.yml` to create the deployment
3. run `kubectl get [resource]` to get information about the [resource]
   * e.g. `kubectl get deployment` - to get information about the deployment
   * to get info on the deployment, replicasets and pods combine them into `kubectl get deploy,rs,pods`
4. run `kubectl get svc` to get the clusterIP go to the webpage the connection should timeout
    * this happens because the clusterIP is only reachable from within kubernetes cluster network

## Task 4: Get a NodePort service running

1. create a kubernetes service for nginx named nginx-service.yml
2. run `kubectl create nginx-service.yml` to create the service
3. run `kubectl get service` to get information about the service
4. go to port 30001 on localhost you may see the modified version of the nginx homepage
   * if you get a unable to connect error the issue is likely that the service isnt reachable from outside the cluster
   * this could be because the nodeIP is private or the port is not exposed correctly
   * you can use port forwarding to get around these issues run `kubectl port-forward service/nginx-svc 8080:80` and go to localhost:8080 to see the modified web page
   * using port forwarding is more reliable since nodeport may be exposed properly depending on cluster setup or network configuration

## Task 5: See what happens when we delete a pod

1. run `kubectl get pods` to get information on all pods
2. run `kubeclt delete pod [podname]` to delete one of the pods
3. rerun the first command to see what happened
4. run `kubectl describe pod [podname]` to get detailed information on the pod

## Task 6: Increase replicas with no downtime 