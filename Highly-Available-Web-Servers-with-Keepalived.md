# Preface

High availability is a function of system design that allows an application to automatically restart or reroute work to another capable system in the event of a failure. In terms of servers, there are a few different technologies needed to set up a highly available system. There must be a component that can redirect the work and there must be a mechanism to monitor for failure and transition the system if an interruption is detected.

The [keepalived](http://keepalived.org/documentation.html) daemon can be used to monitor services or systems and to automatically failover to a standby if problems occur. In this guide, we will demonstrate how to use keepalived to set up high availability for your load balancers. 

Since we use OpenStack as our cloud platform, we had to pull this off using OpenStack’s networking software — Neutron. Neutron has the ability to assign a virtual IP (VIP) to any number of virtual machines. In Openstack, a virtual machine has a default Neutron port providing its default IP address. We can “pair” the VIP with this port. This allows the virtual machine to configure both its default IP and shared IP on a single interface.

The following steps provide an example of how to use a VIP in Openstack to support a high-availability implementation, in this case a Web server running on two instances. Each instance has the following processes installed on it:

* **NGINX**-an open-source HTTP server.
* **Keepalived**-uses the Virtual Router Redundancy Protocol (VRRP) to check the health of pooled instances and dynamically "move" a VIP from a failed instance to a backup. 
* **HAProxy**-a standard Linux infrastructure for managing workload between instances.

We will configure a floating IP address that can be moved with the VIP between two capable web servers.



