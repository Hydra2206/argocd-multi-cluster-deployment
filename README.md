# argocd-multi-cluster-deployment
Deploying apps into multiple clusters using ArogCD hub-spoke model

Steps to perform this project:-
1) created 3 clusters
   eksctl create cluster --name=eksctl-hub-cluster --region=ap-south-1
   eksctl create cluster --name=eksctl-spoke-cluster-2 --region=ap-south-1
   eksctl create cluster --name=eksctl-spoke-cluster-2 --region=ap-south-1

2) learned how to switch contexts for kubectl
   kubectl config get-contexts
   kubectl config use-contexts
   kubectl config current-contexts

3) Installed ArgoCD in hub cluster
4) we are going to access ArgoCD UI in insecure mode means HTTP:80 so for that need to do some changes in configmaps
   added a data: server.insecure: "true" field in configmap "argocd-cmd-params-cm"

5) also changed argocd-server service type from clusterIP to NodePort mode so that it can be accessible from any node
6) Got access to ArgoCD UI using "NodeIP:PortNo" in browser & we know how to get the cred to login as admin into argocd

7) Added other spoke clusters into hub cluster using ArgoCD CLI, first login into argocd cli & then use command to add cluster
   argocd cluster add "context of the cluster that you want to add" --server "NodeIP:PortNo"

8) After adding both spoke cluster to hub, you can create application using ArgoCD UI & deploy your apps into each cluster just by changing the destinations.

That's IT! HAVE FUN GUYS :)
   
