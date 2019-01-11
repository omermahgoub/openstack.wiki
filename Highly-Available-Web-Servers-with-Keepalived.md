
High availability is a function of system design that allows an application to automatically restart or reroute work to another capable system in the event of a failure. In terms of servers, there are a few different technologies needed to set up a highly available system. There must be a component that can redirect the work and there must be a mechanism to monitor for failure and transition the system if an interruption is detected.

The [keepalived](http://keepalived.org/documentation.html) daemon can be used to monitor services or systems and to automatically failover to a standby if problems occur. In this guide, we will demonstrate how to use keepalived to set up high availability for your load balancers. 

Since we use OpenStack as our cloud platform, we had to pull this off using OpenStack’s networking software — Neutron. Neutron has the ability to assign a virtual IP (VIP) to any number of virtual machines. In Openstack, a virtual machine has a default Neutron port providing its default IP address. We can “pair” the VIP with this port. This allows the virtual machine to configure both its default IP and shared IP on a single interface.

The following steps provide an example of how to use a VIP in Openstack to support a high-availability implementation, in this case a Web server running on two instances. Each instance has the following processes installed on it:

* **NGINX**-an open-source HTTP server.
* **Keepalived**-uses the Virtual Router Redundancy Protocol (VRRP) to check the health of pooled instances and dynamically "move" a VIP from a failed instance to a backup. 
* **HAProxy**-a standard Linux infrastructure for managing workload between instances.

We will configure a floating IP address that can be moved with the VIP between two capable web servers.

## Prerequisites
In order to complete this guide, you will need to create four Ubuntu 16.04 servers in your [Bluvalt](https://cloud.bluvalt.com/) account. All of the servers must be located within the same datacenter and should have private networking enabled.

On each of these servers, you will need a non-root user configured with sudo access.

## Lab Setup
![](https://github.com/omermahgoub/openstack/blob/master/Docs/Images/Highly%20Available%20Web%20Servers%20with%20Keepalived.png)      


## Finding Private IP Addresses

The easiest way to find your private IP address is to use curl to grab the private IP address from the instance metadata service. This command should be run from within your instance. On each instance, type:

`curl -sS http://169.254.169.254/latest/meta-data/local-ipv4 && echo`

## Finding Floating IP Address

The easiest, least error-prone way of grabbing the floating IP value is straight from the instance metadata service. Using curl, you can reach out to this endpoint on each of your servers by typing:

`curl -sS http://169.254.169.254/latest/meta-data/public-ipv4 && echo`

## Install and Configure the Web Server
After gathering the data above, we can move on to configuring our services.

We will start off by setting up our backend web servers. Both of these servers will serve exactly the same content. They will only accept web connections over their private IP addresses. This will help ensure that traffic is directed through one of the two HAProxy servers we will be configuring later.

Setting up web servers behind a load balancer allows us to distribute the request burden among some number identical web servers. As our traffic needs change, we can easily scale to meet the new demands by adding or removing web servers from this tier.
### Installing Nginx
We will be installing nginx on our web serving machines to provide this functionality.

Start off by logging in with your sudo user to the two machines that you wish to use as the web servers. Update the local package index on each of your web servers and install Nginx by typing:

`sudo apt-get update`

`sudo apt-get install nginx`

