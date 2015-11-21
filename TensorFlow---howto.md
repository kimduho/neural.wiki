# Beginnings
* [project home](http://www.tensorflow.org/)
* Installation without conflict (using Docker)
```sh
$ sudo yum install -y docker;
$ sudo systemctl start docker.service;
$ ps -ef | grep docker | grep -v docker;
root     16909     1  0 15:02 ?        00:00:00 /usr/bin/docker daemon --selinux-enabled
$ cd ~/; mkdir ./python; cd ./python;
$ vi Dockerfile; # copy from https://github.com/deepcoord/docker/tree/master/python
$ vi start.sh; chmod a+x ./start.sh; cd ../; # copy from https://github.com/deepcoord/docker/tree/master/python
$ sudo docker build --rm -t wooh/python:centos7 python/; # from https://github.com/deepcoord/docker
Sending build context to Docker daemon 4.096 kB
Step 0 : FROM centos:7
Trying to pull repository docker.io/library/centos ... 7: Pulling from library/centos
...
Removing intermediate container 8ff6e292d5c8
Successfully built f8d37b5c2c1b
$ sudo ls /var/lib/docker/containers/38fca4683cb4f755596501ea934969e7b5c45de2aad7aad337dde4a2c086bcc3/
38fca4683cb4f755596501ea934969e7b5c45de2aad7aad337dde4a2c086bcc3-json.log  hostname     resolv.conf.hash
config.json                                                                hosts        secrets                      
hostconfig.json                                                            resolv.conf
$ sudo docker images
[sudo] password for kimduho: 
REPOSITORY          TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
wooh/python         centos7             f8d37b5c2c1b        4 minutes ago       526.6 MB
docker.io/centos    7                   ce20c473cd8a        4 weeks ago         172.3 MB
$ sudo docker run -d -p 22:22 --name tensorflow -t wooh/python:centos715fd48f2f964636b1270dc1bd306809c300407803195b6629e5a4f6d44d9d6b8
Error response from daemon: Cannot start container 15fd48f2f964636b1270dc1bd306809c300407803195b6629e5a4f6d44d9d6b8: Error starting userland proxy: listen tcp 0.0.0.0:22: bind: address already in use
$ sudo docker run -d -p 10022:22 --name tensorflow -t wooh/python:centos7
Error response from daemon: Conflict. The name "tensorflow" is already in use by container 15fd48f2f964. You have to delete (or rename) that container to be able to reuse that name.
$ sudo docker run -d -p 10022:22 --name tensorflow -t wooh/python:centos7
$ sudo docker ps -aq
15fd48f2f964
$ sudo docker ps -a
CONTAINER ID        IMAGE                 COMMAND               CREATED             STATUS              PORTS               NAMES
15fd48f2f964        wooh/python:centos7   "/usr/sbin/sshd -D"   36 seconds ago      Created                                 tensorflow
$ sudo docker rm 15fd
15fd
$ sudo docker run -d -p 10022:22 --name tensorflow -t wooh/python:centos7
38fca4683cb4f755596501ea934969e7b5c45de2aad7aad337dde4a2c086bcc3
$ sudo docker ps -a
CONTAINER ID        IMAGE                 COMMAND               CREATED             STATUS              PORTS                   NAMES
38fca4683cb4        wooh/python:centos7   "/usr/sbin/sshd -D"   4 seconds ago       Up 4 seconds        0.0.0.0:10022->22/tcp   tensorflow
$ ssh woorung@localhost:10022
ssh: Could not resolve hostname localhost:10022: Name or service not known
$ ssh -p 10022 localhost -l woorung
The authenticity of host '[localhost]:10022 ([127.0.0.1]:10022)' can't be established.
RSA key fingerprint is 4b:f3:36:b4:74:26:fc:2b:2a:2d:a6:3b:c8:1e:a5:e5.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '[localhost]:10022' (RSA) to the list of known hosts.
woorung@localhost's password: 
$ df -h .
Filesystem                                                                    Size  Used Avail Use% Mounted on
/dev/mapper/docker-8:20-138752955-38fca4683cb4f755596501ea934969e7b5c45de2aad7aad337dde4a2c086bcc3   99G  499M   93G   1% /
$ exit
logout
Connection to localhost closed.
Connection to localhost closed.
$ sudo docker ps -a
CONTAINER ID        IMAGE       COMMAND       CREATED     STATUS        PORTS       NAMES
38fca4683cb4        wooh/python:centos7   "/usr/sbin/sshd -D"   3 minutes ago       Up 3 minutes        0.0.0.0:10022->22/tcp   tensorflow
$ sudo docker stop 38fc
38fc
$ sudo docker ps -a
CONTAINER ID      IMAGE      COMMAND       CREATED       STATUS            PORTS        NAMES
38fca4683cb4      wooh/python:centos7   "/usr/sbin/sshd -D"   3 minutes ago       Exited (0) 3 seconds ago                       tensorflow
$ sudo docker start 38fc
38fc
$ sudo docker ps -a
CONTAINER ID      IMAGE      COMMAND       CREATED       STATUS            PORTS       NAMES
38fca4683cb4        wooh/python:centos7   "/usr/sbin/sshd -D"   4 minutes ago       Up 2 seconds        0.0.0.0:10022->22/tcp   tensorflow
$ ssh -p 10022 localhost -l woorung
woorung@localhost's password: 
Last login: Mon Nov 16 23:19:40 2015 from 172.17.42.1
[woorung@38fca4683cb4 ~]$ python
Python 2.7.5 (default, Jun 24 2015, 00:41:19) 
[GCC 4.8.3 20140911 (Red Hat 4.8.3-9)] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> import tensorflow as tf
>>> hello = tf.constant('Hello, TensorFlow!')
>>> sess = tf.session()
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'module' object has no attribute 'session'
>>> sess = tf.Session()
I tensorflow/core/common_runtime/local_device.cc:25] Local device intra op parallelism threads: 8
I tensorflow/core/common_runtime/local_session.cc:45] Local session inter op parallelism threads: 8
>>> print sess.run(hello)
Hello, TensorFlow!
>>> a = tf.constant(10)
>>> b = tf.constant(32)
>>> print sess.run(a+b)
42
```
 * Docker Start/Stop
```sh
$ sudo docker ps -aq
66e9e2c0d5c1
# don't run sudo docker rm 66e9; # this command permanently removes the instance 66e9
# don't need to run $ sudo docker run -d -p 10022:22 --name tensorflow -t wooh/python:centos7
$ sudo docker stop 66e9
$ sudo systemctl enable docker.service
$ sudo systemctl stop docker.service
$ sudo getenforce
Enforcing
$ sudo setenforce Permissive
$ sudo vi /etc/sysctl.conf
net.ipv4.ip_forward=1
$ sudo reboot
$ sudo systemctl start docker.service
$ sudo docker ps -aq
66e9e2c0d5c1
$ sudo docker start 66e9
$ ssh kimduho@localhost -p 10022
```
* Check TensorFlow installation path
```sh
$ pip show tensorflow
---
Metadata-Version: 2.0
Name: tensorflow
Version: 0.5.0
Summary: TensorFlow helps the tensors flow
Home-page: http://tensorflow.com/
Author: Google Inc.
Author-email: opensource@google.com
License: Apache 2.0
Location: /usr/lib/python2.7/site-packages
Requires: six, numpy
```
