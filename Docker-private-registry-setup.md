<pre>

Install Private Docker Registry on Centos 7
Update all packages and install docker registry

#yum update
#yum install docker-registry
#systemctl enable docker-registry.service
#service docker-registry start
</pre>

<pre>
Change your customized registry storage path if you need.

vi /etc/docker-registry.yml

search the storage path location and change it.

local
storage_path =

</pre>
<pre>

Once the changes are completed restart docker registry.

To verify the docker registry, use curl command

#curl 192.168.1.88:5000
“\”docker-registry server\””
</pre>

</pre>
<pre>

That’s it!! Your insecure registry is working now.

Browse your Insecure Registry docker registry

http://192.168.1.88:5000/
Tag your images to push to registry

</pre>


<pre>
Example
#docker tag <imageID> 192.168.1.88:5000/centos
Run your insecure docker registry with docker

#service docker stop
#docker -d --insecure-registry 192.168.1.88:5000 &
or

change your docker startup script with insecure registry

#vi /usr/lib/systemd/system/docker.service
add insecure registry url on ExecStart

–insecure-registry 192.168.1.88:5000

Example entry

ExecStart=/usr/bin/docker -d $OPTIONS \
 $DOCKER_STORAGE_OPTIONS \
 $DOCKER_NETWORK_OPTIONS \
 $ADD_REGISTRY \
 $BLOCK_REGISTRY \
 --insecure-registry 192.168.1.88:5000
Push your images
#docker push 192.168.1.88:5000/centos
Your images will successfully be pushed to insecure registry

Pull your images
change your docker startup script with insecure registry as per previous step

#docker pull 192.168.1.88:5000/centos
You are done with insecure registry
</pre>
Secure Docker Private Registry
In order to use docker registry with secure URL, try to install apache and configure SSL.

install apache with mod SSL.

#yum install httpd mod_ssl
Create user authentication using htpasswd for docker registry

# htpasswd -c /etc/httpd/.htpasswd USERNAME
create your SSL certificate whether Self Signed or valid SSL cert, open your ssl.conf and add proxy settings before </VirtualHost>

#vi /etc/httpd/conf.d/ssl.conf

ProxyRequests off
 ProxyPreserveHost on
 ProxyPass / http://127.0.0.1:5000/
 ProxyPassReverse / http://127.0.0.1:5000/
<Location />
 Order deny,allow
 Allow from all
AuthName "Registry Authentication"
 AuthType basic
 AuthUserFile "/etc/httpd/.htpassword"
 Require valid-user
 </Location>
# Allow ping and users to run unauthenticated.
 <Location /v1/_ping>
 Satisfy any
 Allow from all
 </Location>
 # Allow ping and users to run unauthenticated.
 <Location /_ping>
 Satisfy any
 Allow from all
 </Location>
Change the valid SSL certificate paths

SSLCertificateFile
SSLCertificateKeyFile
Now you try to restart httpd service.

# service httpd restart
Browse your registry with SSL and make sure it works.

https://192.168.1.88/
Now you can login to private registry server

docker login https://192.168.1.88/
provide your username and password, the same you provided when creating the htpasswd file.

-Push your images to docker registry
#docker push 192.168.1.88/centos
 

Docker registry itself authentication setup
New private docker repository moved as docker distribution. Once you installed docker registry.

Create htpasswd in any file, example /etc/nginx/.htpasswd

example,

# htpasswd -c /etc/nginx/.htpasswd admin
Once done, modify the following docker distribution configuration config

vi /etc/docker-distribution/registry/config.yml
add the additional auth configuration.

auth:
 htpasswd:
 realm: basic-realm
 path: /etc/nginx/.htpasswd
 

Example config.yml file

version: 0.1
log:
 fields:
 service: registry
storage:
 cache:
 layerinfo: inmemory
 filesystem:
 rootdirectory: /var/lib/registry
http:
 addr: :5000
auth:
 htpasswd:
 realm: basic-realm
 path: /etc/nginx/.htpasswd
Restart docker registry service.

Done, before you push or pull the images. you must log in the Docker registry.

docker login 192.168.1.88:5000
</pre>