##### you need to pass following cmnd before dealing with HPA 
# as it needs the metrics server according to which one scale the pod horizontally or vertically but before that you need to make few configs which are listed below:

Think of Metrics Server as a fitness tracker for your Kubernetes cluster. Commands like kubectl top nodes (CPU/RAM usage) and autoscalers can't work without it.

In local or lab clusters, Metrics Server often fails to talk to each node's kubelet (the agent running on every machine in your cluster) because of HTTPS certificate checks. Those commands install it, turn off that strict check for testing, and restart it so the new setting takes effect.

What Each Command Does (Plain English)
Download and install the fitness tracker

Bash
# kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml (to install the metrics server)
Purpose: Creates the Metrics Server app and the permissions it needs inside your cluster.

Check it worked: kubectl -n kube-system get pods shows a metrics-server-... pod.

Open its config file in your terminal

Bash

# kubectl -n kube-system edit deployment metrics-server
# (to open the metrics file to edit the the metric file to bypass few security rules)
Purpose: Lets you edit the live blueprint (Deployment) of Metrics Server in your default text editor (like vi or nano).

Check it worked: Saving and exiting prints deployment.apps/metrics-server edited.

Add the two flags under container.args
# (following are two line you need to add withing the container section of the file )
# --kubelet-insecure-tls

Purpose: Tells Metrics Server, "Don't reject a node just because its HTTPS certificate is self-signed or not from a public authority." Good for learning/local labs; avoid in production because it lowers security.

# --kubelet-preferred-address-types=InternalIP,Hostname,ExternalIP

Purpose: Tells Metrics Server how to dial the node—try its private local IP first, then its hostname, then its public/external IP.

Restart it so the new settings apply

Bash
# (rolling out new updates on the pods)
# kubectl -n kube-system rollout restart deployment metrics-server

Purpose: Replaces the running pod(s) one by one so they boot up with the two flags you added.

Check it worked: kubectl -n kube-system rollout status deployment metrics-server finishes cleanly, then kubectl top nodes prints CPU and memory numbers after a minute.


# now create a pod WITH

kubectl run -i --tty load-generator --image=busybox -n apache /bin/sh

and run this script then:- 

while true; do wget -q -o- http://apache-svc.apache.svc.cluster.local;
done;

the above script will stress out the website till not stopped with ctrl+c 
yoyu can then see the increasing replicas with cmd 
# kubectl top pod -n apache

## ####################################################### ################
<h1>VPA</h1>

1. visit the autoscaler repo on kubernetes => clone => go to doc and download the essentional for vpa