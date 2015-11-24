# Beginnings
* [project home](http://www.tensorflow.org/)
* Installation without conflict (using Docker)
 * details: [https://github.com/kimduho/docker/wiki/Docker-Basics]
 * hello world!
```sh
$ sudo docker ps -a
CONTAINER ID        IMAGE                 COMMAND               CREATED             STATUS              PORTS               NAMES
15fd48f2f964        wooh/python:centos7   "/usr/sbin/sshd -D"   36 seconds ago      Created                                 tensorflow
$ sudo docker run -d -p 10022:22 --name tensorflow -t wooh/python:centos7
38fca4683cb4f755596501ea934969e7b5c45de2aad7aad337dde4a2c086bcc3
$ sudo docker ps -a
CONTAINER ID        IMAGE                 COMMAND               CREATED             STATUS              PORTS                   NAMES
38fca4683cb4        wooh/python:centos7   "/usr/sbin/sshd -D"   4 seconds ago       Up 4 seconds        0.0.0.0:10022->22/tcp   tensorflow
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
