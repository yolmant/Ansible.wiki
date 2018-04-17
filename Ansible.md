<p align="center"> <img width="300" height="300" src="https://azuqua.com/wp-content/uploads/2018/04/AppLogo_Ansible_Tower.png"> </p>


Ansible is an open source automation platform. It supports managing the configurations of Unix-like and Microsoft windows systems. It is very, very simple to setup and yet powerful. Ansible can help you with configuration management, application deployment, task automation. It can also do IT orchestration, where you have to run tasks in sequence and create a chain of events which must happen on several different servers or devices. An example is if you have a group of web servers behind a load balancer.

With Ansible you can start to do real work in just minutes due to its simple, human-readable language. Altogether its powerful capabilities allow orchestration of your entire application lifecycle regardless of where it’s deployed. And Ansible’s agentless architecture means it is one less thing to keep secure. 

<p align="center"> <img src="https://d1jnx9ba8s6j9r.cloudfront.net/blog/wp-content/uploads/2016/12/Nasa-Case-Study-What-Is-Ansible-Edureka.png"> </p>


Ansible automation language runs through playbooks. Playbooks are Ansible’s configuration management scripts. they contain set of policies that you want in your remote systems to enforce, or a set of steps in a general IT process. Playbooks are written and developed in a simple text language, syntax that are use in playbooks are totally different from normal commands. this is due to Ansible's architecture

## Architecture

Ansible has two types of servers: controlling machines and nodes. First, there is a single controlling machine which is where orchestration begins. Nodes are managed by a controlling machine over SSH. To orchestrate nodes, Ansible deploys modules to nodes over SSH. Modules are temporarily stored in the nodes and communicate with the controlling machine through a JSON (JavaScript object Notation) protocol over the standard output. When Ansible is not managing nodes, it does not consume resources because no daemons or programs are executing for Ansible in the background because it use an agentless arquitecture.

Unlike Puppet or Chef it doesn’t use an agent on the remote host. Instead Ansible uses SSH which is assumed to be installed on all the systems you want to manage. Also it’s written in Python which needs to be installed on the remote host. This means that you don’t have to setup a client server environment before using Ansible, you can just run it from any of your machines and from the clients point of view there is no knowledge of any Ansible server

<p align="center"><img src="https://tekslate.com/wp-content/uploads/2016/05/Capture.321.png"></p>
