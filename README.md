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
2. run `kubectl create -f nginx-service.yml` to create the service
3. run `kubectl get service` to get information about the service
4. go to port 30001 on localhost you may see the modified version of the nginx homepage
   * if you get a unable to connect error the issue is likely that the service isnt reachable from outside the cluster
   * this is a common error when using docker desktop and WSL2 as sometimes this doesn't expose nodeports to windows reliably
   * you can use port forwarding to get around these issues run `kubectl port-forward service/nginx-svc 8080:80` and go to localhost:8080 to see the modified web page
   * using port forwarding is more reliable since nodeport may be exposed properly depending on cluster setup or network configuration

## Task 5: See what happens when we delete a pod

1. run `kubectl get pods` to get information on all pods
2. run `kubeclt delete pod [podname]` to delete one of the pods
3. rerun the first command to see what happened
4. run `kubectl describe pod [podname]` to get detailed information on the pod

## Task 6: Increase replicas with no downtime 

* Method 1: Edit the deployment file in real-time:
  1. run `kubectl get deployment` to check how many replicas there are
  2. run `kubectl edit deployment nginx-deployment` to open the deployment file for nginx-deployment
  3. in the deployment file change the number of replicas to 4 and save the change
  4. rerun the get command to check the changes have been made 
* Method 2: Apply a modified deployment file:
  1. in the yaml file for the deployment edit the number of replicas to 5
  2. run `kubectl apply -f nginx-deploy.yml` this apply the changes you made to the yml file to the deployment
  3. run the get command to check the changes have been made
* Method 3: Use the scale command:
  1. run `kubectl scale --replicas=6 deployment nginx-deployment` this scales the number of replicas up
  2. run the get command to check the changes have been made

## Task 7: Delete K8s deployments and services

1. run `kubectl delete -f nginx-deploy.yml` and `kubectl delete -f nginx-service.yml` to delete the deployment and service
  * this also deletes the replicasets and pods
2. run `kubectl get deploy,svc,pods,rs` to check everything was deleted correctly
  
## Task 8: K8s deployment of NodeJS Sparta test app 

![app-architecture](Images/app-architecture.PNG)

* monolithic:
  1. create a deployment file and a service file for the app
  2. run the create command on both of the files for the app
  3. use port-forwarding to run the app on port 8080
  4. check the web page
* 2-tier:
  1. within you deploy and service files add a new deployment/service for the app
  2. modify your app deployment to include the MONGODB_URI environment variable and give it the corresponding value
  3. rerun or apply the changes
  4. re-use port-forwarding to run the app on port 8080
  5. re-check the web page it should now be in global mode

# Day 2

## Task 1: Create 2-tier deployment with PV for database 

1. create a new file for your pvc
2. add the pvc to your database
3. run the command to create your vpc and apply the change to the db
4. run the app and add a score to the scoreboard
5. delete the deployment - make sure the webpage isnt working
6. rerun the deployment and go to the webpage check if your score is still there

![pvc-architecture](/Images/pvc-architecture.PNG)
* this diagram shows the pod containing the app connecting to the pod containing the database and the database pod connecting to the persistent storage
  * the app and db are connected through the service layer (not pictured)
  * the db is connected to mounted volume which is then connected to persistent storage by kubernetes via pvc and pc

## Task 2: Research types of autoscaling with K8s 

* there are 5 types of autoscaling in k8:
  * Horizontal Pod Autoscaler (HPA) - continuously monitors pod metric and scales up or down when usage crosses predefined thresholds
    * pros:
      * ensures application can handle fluctuating workloads
      * helps optimise resource usage dynamically
      * works well with stateless applications
    * cons:
      * scaling speed is limited by polling intervals
      * not ideal for stateful applications with complex dependencies
  * Autoscaling pods based on custom metrics - custom metrics are collected from a monitoring system then HPA scales workloads based on these metric rather than just CPU or memory usage
    * pros:
      * allows scaling to be more application-specific
      * more accurate in some cases
      * works well for complex applications
    * cons:
      * requires additional monitoring infrastructure
      * more complex to configure
      * requires explicit support from the applications monitored
  * Vertical Pod Autoscaler (VPA) - analyzes historical resource usage and recommends or enforces pod resource allocation, if a pod requires more resources it is restarted with updated limits
    * pros:
      * reduces manual tuning of resource requests
      * prevents pods from running out of memory or CPU
      * works well for workloads with stable pod counts
    * cons:
      * pod restarts may cause downtime
      * not ideal for scaling out applications
  * Cluster Autosclaer - monitors pending pods, if pods are waiting new nodes are provisioned and underutilised nodes are removed
    * pros:
      * ensure workloads always have enough resources
      * reduce costs b remove unused nodes
      * works well alongside HPA and VPA
    * cons:
      * scaling new nodes takes time causing delays
      * not useful for clusters with fixed hardware
      * incorrect configuration can increase cost of cluster
* Event-driven autoscaling with KEDA - monitors external event sources and scales pods dynamically when predefined conditions are met, can trigger based on real-time events unlink HPA
  * pros:
    * enables detailed, real-time based on external events
    * supports a wide range of event sources
    * reduces unnecessary resource consumption during idle periods
  * cons:
    * requires additional configurations for event sources
    * not suitable for worklods without event based triggers

## Task 3: Use Horizontal Pod Autoscaler (HPA) to scale the app

1. set up a horizontal pod autoscaler with a minimum replica of 2 and max replica of 10
2. set the scaletargetref as the app
3. add resource requests and limits to your app - so the scaler knows when to act
   * if the limits are set too low the replicas will crash during testing and if they are too high it won't scale so try to aim for a good middle ground
4. create the hpa and apply the changes to the app
5. run `kubectl get hpa -w` to get real-time updates on the hpa
6. download apachebench and in a seperate terminal set up the port-forwarding and ab test the app
7. in the terminal with the hpa you should see the number of replicas gradually increase during the test (if limits are set correctly)

![scaling](/Images/scaling.PNG)

## Task 4: Remove PVC and retain data in Persistent Volume 

1. add a hostpath to your pv this tells mongo where to store the data
   * to use a file on your local machine as a /mnt/ at the beginning of the path
2. apply the changes to the pv
3. make sure the app is still running in global mode
   * this is because any issues with the pv and pvc will prevent the db from working
4. add a score to the scoreboard
5. delete the pv and pvc then remake them
6. check the score is still there

# Day 3

## Task 1: Setup minikube on a cloud instance running Ubuntu 24.04 LTS 

1. set up an EC2 instance:
   * image: ubuntu 24.04LTS
   * type: t3.small
2. ssh into your instance
3. run update and upgrade commands
4. run `sudo apt install docker.io`
   * to avoid using sudo for docker commands run `sudo usermod -aG docker ubuntu`
5. run `curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"` and `sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl` to install kubectl
6. run `sudo apt-get install -y conntrack` to install conntrack which is required for minikube functionality
7. run `curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64` to download the minikube binary
8. run `sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64` to install minikube
9. run `minikube start --driver=docker` to start minikube
10. run `minikube status` to check it is running correctly

## Task 2: Deploy on three apps on one cloud instance running minikube 

* example service and deploy files for each app can be found in the k8s-yaml-definitions/vm-apps-example folder
* when you log into the vm run `minikube start` to start minikube if you don't your command won't work

1. App 1: 
   1. on your ec2 instance set up a service and deploy file for your image
   2. install nginx
   3. run `minikube ip` to get the ip of the minikube cluster
   4. in the nginx sites-available/default file add "proxypass http://[minikubeip]:30001" in the location block - this uses nginx as a reverse proxy to allow the browser to connect to the cluster
   5. reload nginx to make sure the change was applied
   6. go to http://{public ip} and you should see the webpage
   7. ![dream-team](/Images/dreamteam.PNG)
2. App 2:
   1. edit your vm security group to allow traffic on port 9000
   2. create a service and deploy file for app2
   3. in a seperate terminal on the same vm and run `minikube start` and run `minikube tunnel`
      * minikube tunnel is used to give an external ip to the loadbalancer services (in this case app 2 and 3)
   4. in nginx sites-available/default add a new server block below the default one that listens on port 9000
   5. add a location block to the server block and add "proxypass http://[minikubeip]:30002"
   6. reload nginx to make sure the changes are applied
   7. go to http://{public ip}:9000 and you should see the webpage
   8. ![wonderland](/Images/wonderland.PNG)
3. App 3:
   1. create a service and deploy for app3
   2. in nginx sites-available/default and a new location block below the default one
   3. run `kubectl get svc` to check the nodeport assigned to the service
      * this will be under ports its the number after the colon
   4. the new location block should have `location /hello` 
      * this tells nginx to redirect traffic on http://[vmip]/hello to this app even though its listening on the same port as app1
   5. add "proxypass http://[minikubeip]:[nodeport]"
   6. reload nginx to make sure the changes are applied
   7. go to http://{public ip}/hello and you should see the webpage
   8. ![hello-minikube](/Images/hello-minikube.PNG)

* once finished don't forget to run `kubectl delete -f [file]` on each of your files

## Task 3: Use Kubernetes to deploy the Sparta test app in the cloud 

1. use your service, deploy, hpa and pv files from previous tasks and copy them over to the vm
   * set the storage of the pv and pvc to 100Mi
   * set the hpa to min 2 and max 10 replicas
   * set the nodePort of the app to port 30001
2. run `minikube ip` to get he ip of the minikube cluster
3. edit the nginx sites-available/default file default location block to `proxy pass http://[minikubeip]:30001` and restart nginx
4. go to the public ip of the vm and you should see the app running
5. add a score to the scoreboard and delete and recreate the pv and pvc to check if the db is persitent
6. download apache bench and in a seperate terminal run `kubectl get hpa -w` and in the original terminal run a load testing command
![sparta-app-hpa](/Images/sparta-app-hpa.PNG)
1. make sure that `minikube start` happens automatically on re-start of the instance
     1. in the /etc/systemd/system/ make a minikube.service file
         * an example file is in the vm-apps-example/sparta-app folder
     2. enable the service
     3. check the service status if it is enabled then it will run when the vm starts up and start minikube