
<h1>Docker </h1>
***

<pre>
Docker Learning Notes
How to install docker on Centos 6 ( Redhat Linux 6)

yum -y install docker-io

start docker service 

service docker start

chkconfig  docker on

</pre>
<pre>
How to install a test image on docker

1- go to google  , 
2- Seach for docker hub 
3- Brows image you want to install


https://hub.docker.com/r/library/mysql/tags/


Run a first docker image, 

docker  run busybox:1.24 echo " Helo World"

Some useful command

docker search nginx ( i.e) 
docker run busybox:1.24 ls /bin
Host to run docker container in background
docker  run -i -t busybox:1.24
Runing Container in detached mode

[root@puppet ~]# docker  run -d busybox:1.24  sleep 25
e36a1334c3cb91baf25abab0a925efd6a6ed3a5988be5df2e12ea6ad3a2b7b10
[root@puppet ~]# docker  ps -a
Docker Ps command

[root@puppet ~]# docker  run -d busybox:1.24  sleep 25
e36a1334c3cb91baf25abab0a925efd6a6ed3a5988be5df2e12ea6ad3a2b7b10

# ps -a give you previously running commands 
[root@puppet ~]# docker  ps -a
CONTAINER ID        IMAGE               COMMAND                CREATED             STATUS                      PORTS               NAMES
e36a1334c3cb        busybox:1.24        "sleep 25"             11 seconds ago      Up 10 seconds                                   hungry_wilson
d1b4e686544a        busybox:1.24        "sleep 25"             45 seconds ago      Exited (0) 19 seconds ago                       sad_poincare
198c356e68ff        busybox:1.24        "sh"                   4 minutes ago       Exited (0) 3 minutes ago                        backstabbing_leakey
985ad61102fa        busybox:1.24        "cat /etc/httpd/conf   2 hours ago         Exited (1) 2 hours ago                          distracted_hodgkin
09722f7ec18f        busybox:1.24        "cat /etc/httpd/conf   2 hours ago         Exited (1) 2 hours ago                          suspicious_davinci
96182c39d626        busybox:1.24        "cat /etc/resolv.con   2 hours ago         Exited (0) 2 hours ago                          fervent_newton
ef21943b61d5        busybox:1.24        "cat /etc/hosts"       2 hours ago         Exited (0) 2 hours ago                          backstabbing_feynman
bb8473831503        busybox:1.24        "ls -lrt /home/"       3 hours ago         Exited (0) 3 hours ago                          jovial_lumiere
7a1f6617ddcf        busybox:1.24        "ls -lrt /home/"       19 hours ago        Exited (0) 19 hours ago                         agitated_ritchie
d4b2f1599662        busybox:1.24        "ls -lrt /bin/"        19 hours ago        Exited (0) 19 hours ago                         kickass_darwin
20c73632bb2d        busybox:1.24        "echo ' Helo World'"   19 hours ago        Exited (0) 19 hours ago                         silly_euclid
fea011ca6791        busybox:1.24        "ls /home/"            20 hours ago        Exited (0) 20 hours ago                         kickass_jones
4853ae1f5178        busybox:1.24        "ls /"                 20 hours ago        Exited (0) 20 hours ago                         agitated_engelbart
dc6359480556        busybox:1.24        "echo 'Hello World'"   20 hours ago        Exited (0) 20 hours ago                         cranky_fermi
7c6ddadb4f32        busybox:1.24        "localy"               20 hours ago                                                        modest_jones
[root@puppet ~]# docker  ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
e36a1334c3cb        busybox:1.24        "sleep 25"          13 seconds ago      Up 12 seconds                           hungry_wilson
Remove container

docker  run --rm busybox:1.24

How to run a docker with customise name


docker  run --name helo-worl busybox:1.24

# If we list running dockers you can see NAME on right coloum.

docker  ps -a
CONTAINER ID        IMAGE               COMMAND                CREATED             STATUS                     PORTS               NAMES
00e7eec980f4        busybox:1.24        "sh"                   7 seconds ago       Exited (0) 5 seconds ago                       helo-worl
e36a1334c3cb        busybox:1.24        "sleep 25"             2 hours ago         Exited (0) 2 hours ago                         hungry_wilson
d1b4e686544a        busybox:1.24        "sleep 25"             2 hours ago         Exited (0) 2 hours ago                         sad_poincare
198c356e68ff        busybox:1.24        "sh"                   3 hours ago         Exited (0) 3 hours ago                         backstabbing_leakey
985ad61102fa        busybox:1.24        "cat /etc/httpd/conf   5 hours ago         Exited (1) 5 hours ago                         distracted_hodgkin
09722f7ec18f        busybox:1.24        "cat /etc/httpd/conf   5 hours ago         Exited (1) 5 hours ago                         suspicious_davinci
96182c39d626        busybox:1.24        "cat /etc/resolv.con   5 hours ago         Exited (0) 5 hours ago                         fervent_newton
ef21943b61d5        busybox:1.24        "cat /etc/hosts"       5 hours ago         Exited (0) 5 hours ago                         backstabbing_feynman
bb8473831503        busybox:1.24        "ls -lrt /home/"       5 hours ago         Exited (0) 5 hours ago                         jovial_lumiere
7a1f6617ddcf        busybox:1.24        "ls -lrt /home/"       22 hours ago        Exited (0) 22 hours ago                        agitated_ritchie
d4b2f1599662        busybox:1.24        "ls -lrt /bin/"        22 hours ago        Exited (0) 22 hours ago                        kickass_darwin
20c73632bb2d        busybox:1.24        "echo ' Helo World'"   22 hours ago        Exited (0) 22 hours ago                        silly_euclid
fea011ca6791        busybox:1.24        "ls /home/"            22 hours ago        Exited (0) 22 hours ago                        kickass_jones
4853ae1f5178        busybox:1.24        "ls /"                 22 hours ago        Exited (0) 22 hours ago                        agitated_engelbart
dc6359480556        busybox:1.24        "echo 'Hello World'"   22 hours ago        Exited (0) 22 hours ago                        cranky_fermi
7c6ddadb4f32        busybox:1.24        "localy"               22 hours ago                                                       modest_jones


How to inspect Docker
1- Create a  new docker 

#docker  run -d busybox:1.24 sleep 100
5dbe6bf3cc71e07fa976febe86cffe69cfa0358d9223ebd4616aeb20a1619ecf

2- Copy output and 

#docker  inspect 5dbe6bf3cc71e07fa976febe86cffe69cfa0358d9223ebd4616aeb20a1619ecf


output ...


    "Id": "5dbe6bf3cc71e07fa976febe86cffe69cfa0358d9223ebd4616aeb20a1619ecf",
    "Created": "2017-05-30T20:06:36.171202485Z",
    "Path": "sleep",
    "Args": [
        "100"
    ],
    "State": {
        "Running": true,
        "Paused": false,
        "Restarting": false,
        "OOMKilled": false,
        "Dead": false,
        "Pid": 28239,
        "ExitCode": 0,
        "Error": "",
        "StartedAt": "2017-05-30T20:06:36.832187526Z",
        "FinishedAt": "0001-01-01T00:00:00Z"
    },
    "Image": "437595becdebaaaf3a4fc3db02c59a980f955dee825c153308c670610bb694e1",
    "NetworkSettings": {
        "Bridge": "",
        "EndpointID": "3a7814afd33a9f476c4f99d6d47903fd388e6253305d707f84bc0981874fdd26",
        "Gateway": "172.17.42.1",
        "GlobalIPv6Address": "",
        "GlobalIPv6PrefixLen": 0,
        "HairpinMode": false,
        "IPAddress": "172.17.0.22",
        "IPPrefixLen": 16,
        "IPv6Gateway": "",
        "LinkLocalIPv6Address": "",
        "LinkLocalIPv6PrefixLen": 0,
        "MacAddress": "02:42:ac:11:00:16",
        "NetworkID": "172812c19bda789775e3b2d0106384c4256fdd40524424412b0b64b8e9703000",
        "PortMapping": null,
        "Ports": {},
        "SandboxKey": "/var/run/docker/netns/5dbe6bf3cc71",
        "SecondaryIPAddresses": null,
        "SecondaryIPv6Addresses": null
Docker Tomcat as an example
1- Go to docker hub website 
2- go to linux console
3- run docker command with plugins 
#docker run -it -p 8888:8080 tomcat:8.0 

Docker is command 
run -it " is an action"
-p for port 
8888 is source port open for public 
8080 is tomcat port running under tomcat 
tomcat container name
8.0 is version we found in docker hub website
4- Run ps command to verify status
#docker ps -a 


5- How to run docker in backend ? 


#docker run -it -p  8888:8080 -d tomcat:8.0 

Now docker is running in back ground with tomcat.
We can go to browser an  type ipaddress of machine that running docker with port number 8888


6- See docker log 
a) docker ps -a 


#docker ps -a
CONTAINER ID        IMAGE               COMMAND                CREATED              STATUS                        PORTS                    NAMES
d9680350e13a        tomcat:8.0          "catalina.sh run"      About a minute ago   Up About a minute             0.0.0.0:8888->8080/tcp   naughty_feynman   
e209eec13067        tomcat:8.0          "catalina.sh run"      18 minutes ago       Exited (130) 12 minutes ago                            sharp_bartik      
5dbe6bf3cc71        busybox:1.24        "sleep 100"            19 hours ago         Exited (0) 19 hours ago                                cocky_swartz      
00e7eec980f4        busybox:1.24        "sh"                   19 hours ago         Exited (0) 19 hours ago                                helo-worl         
e36a1334c3cb        busybox:1.24        "sleep 25"             22 hours ago         Exited (0) 22 hours ago                                hungry_wilson     
   
b) docker logs e209eec13067
#docker logs id_from_previous_command
Docker image layer


Docker image layers are stack , 



 Writeable  ||| Container |||||||||
 add apache ||| Image |||||||||||||    
 add emcase ||| Image |||||||||||||
  ||||| Base Image Redhat Linux |||
||||||| Bootfs Kernel  ||||||||||||  



How to check docker cotnainer image run history command 

# docker history busybox:1.24
IMAGE               CREATED             CREATED BY                                      SIZE                COMMENT
437595becdeb        14 months ago       /bin/sh -c #(nop) CMD ["sh"]                    0 B
920777304d1d        14 months ago       /bin/sh -c #(nop) ADD file:47ca6e777c36a4cfff   1.113 MB


<pre>
 


Major difference in a container and an image 
is the top writable layer. 


An image is an ordered collection of root filesystem changes and the corresponding execution parameters for use within a container runtime. Images are read-only.

https://docs.docker.com/glossary/?term=image
A container is an active (or inactive if exited) stateful instantiation of an image.

https://docs.docker.com/glossary/?term=container


</pre>

<pre>
How to create your own docker image
1- Spin up a container from a base image. 
2- Install git package in the container
commit changes made in the container
#docker  run -it debian.jessie

after installing a debian container we will 

## New host console Debian loaded container ### 
let install git 
# apt-get install git -y 
# exit 
back to primary host command promt
3-  Docker commit command would save the changes we made to the docker continer's file system new image 
docker commit contaier_id repo_name:tag


4- first get the id of the contaier
#docker ps -a 
docker  ps -a
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS                     PORTS               NAMES
f85d49fd02f0        debian:jessie       "/bin/bash"         8 minutes ago       Exited (1) 4 minutes ago                       sharp_blackwell


5-  Prepare command for commit

#docker commit f85d49fd02f0 talha/debian:1.00

wait this might take few minutes and give you following output. 

[root@puppet ~]# docker commit f85d49fd02f0 talha/debian:1.00
0f9531408faaa710119fc96db9f4f0685cbfd1aad51d7e346f65532ee7326347
[root@puppet ~]#



6- Validation , 

type command docker images and now we can see a newly created image  "talha/debian "

docker images
REPOSITORY          TAG                 IMAGE ID            CREATED              VIRTUAL SIZE
talha/debian        1.00                0f9531408faa        About a minute ago   218.9 MB
tomcat              8.0                 8896c3251bb6        7 days ago           357.3 MB
debian              jessie              b7ccb5a012ed        3 weeks ago          123.5 MB
busybox             1.24                437595becdeb        14 months ago        1.113 MB
[root@puppet ~]#


</pre>
 
 
 7-  Now image is ready , lets boat newly created image 
 
 
[root@puppet ~]# docker  images
REPOSITORY          TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
talha/debian        1.00                0f9531408faa        3 minutes ago       218.9 MB
tomcat              8.0                 8896c3251bb6        7 days ago          357.3 MB
debian              jessie              b7ccb5a012ed        3 weeks ago         123.5 MB
busybox             1.24                437595becdeb        14 months ago       1.113 MB
[root@puppet ~]# docker run -it talha/debian:1.00
root@db0f19f5f358:/# 


Ansible
Ansible as configuration management , How to use playbook with Ansible,

Install ansible from epel repo on centos

#yum install ansible



A simple step to verify ansible 

#cp /etc/ansible /etc/ansible-backup 
#vi /etc/ansible/hosts
[web]
192.168.23.29
:wq

#ansible all -m ping
tjilal@192.168.2.29 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}


</pre>