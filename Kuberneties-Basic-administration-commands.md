Kubernetes 

<pre>
	Deploying first image
</pre>
<pre>

	kubectl run my-nginx --image=nginx --replicas=2 --port=80
</pre>
<pre>

	kubectl get pods
</pre>
<pre>

	kubectl delete deployment my-nginx   # ( This is only if we have to detele pod ) 
</pre>

<pre>

	 kubectl expose deployment my-nginx --port=80 --type=LoadBalancer  

Access Container from outside the network;
</pre>
<pre>

	kubectl delete deployment my-nginx
</pre>

<pre>

	kubectl get services

</pre>
<pre>

</pre>


<pre> 

apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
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
        image: nginx:1.7.9
        ports:
        - containerPort: 80

</pre>