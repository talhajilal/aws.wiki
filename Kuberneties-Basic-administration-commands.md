Kubernetes 

<pre>
	Deploying first image
	kubectl run my-nginx --image=nginx --replicas=2 --port=80
	kubectl get pods
	kubectl delete deployment my-nginx   # ( This is only if we have to detele pod ) 
	 kubectl expose deployment my-nginx --port=80 --type=LoadBalancer  
Access Container from outside the network;
	kubectl delete deployment my-nginx


	kubectl get services


</pre>