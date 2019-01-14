
This document provides instructions on how to access Openstack API's for Bluvalt/ STC Cloud Virtual Datacenters. It is not intended for this document to be a reference guide for how to use Openstack API's, for these the reader is kindly instructed to consult Openstack API reference available online at [Openstack documentation](http://developer.openstack.org/api-guide/quick-start/index.html). The document will cover accessing the API using curl and openstack CLI.

## Accessing Openstack API's using curl
The first step to access Openstack APIs is to get an access token using the identity end point. This is done through issuing a POST request to the /tokens end point. Replace "your username", "your password" and "your openstack tenant name" with your corresponding credentials.

### RUH1
```
curl -i  -H "Content-Type: application/json" -d '{"auth": {"passwordCredentials":{"username":"your username","password":"your password"},"tenantName":"your openstack tenant name"}}' https://api-ruh1-vdc.bluvalt.com/identity/v2.0/tokens ; echo
```

Upon successful authentication the API will return a response which will contain the access token in JSON format. Below is a listing of the access element of the returned response.

The "token:id" field contains the access token that you can use to call other openstack APIs e.g. compute, network, image etc.  For example we can use the generated token to list the virtual machines that are deployed in the tenant as in the request below. Replace token with the token that you extracted from above and replace tenant-id with the tenant-id.

```
curl -H "Content-Type: application/json" -H "X-Auth-Token: token" https://api-ruh1-vdc.bluvalt.com/compute/v2/tenant-id/servers ; echo
```
### RUH2
```
curl -i  -H "Content-Type: application/json" -d '{"auth": {"passwordCredentials":{"username":"your username","password":"your password"},"tenantName":"your openstack tenant name"}}' https://api-ruh1-vdc.bluvalt.com/identity/v2.0/tokens ; echo
```

Upon successful authentication the API will return a response which will contain the access token in JSON format. Below is a listing of the access element of the returned response.

The "token:id" field contains the access token that you can use to call other openstack APIs e.g. compute, network, image etc.  For example we can use the generated token to list the virtual machines that are deployed in the tenant as in the request below. Replace token with the token that you extracted from above and replace tenant-id with the tenant-id.

```
curl -H "Content-Type: application/json" -H "X-Auth-Token: token" https://api-ruh1-vdc.bluvalt.com/compute/v2/tenant-id/servers ; echo
```

### JED1

```
curl -i  -H "Content-Type: application/json" -d '{"auth": {"identity": {"methods": ["password"],"password": {"user": {"domain":{"name": "jed1"},"name": "your username","password": "your password"}}},"scope": {"project": {"domain":{"name":"jed1"},"name": "your teneant name"}}}}' https://api-jed1-vdc.bluvalt.com/identity/v3/auth/tokens ; echo
```
Upon successful authentication the API will return a response which will contain the access token in JSON format. Below is a listing of the access element of the returned response.
```
HTTP/1.1 201 Created
Date: Thu, 12 Jan 2017 14:35:56 GMT
X-Application-Context: application:8080
Date: Thu, 12 Jan 2017 14:35:56 GMT
X-Subject-Token: token
Vary: X-Auth-Token
x-openstack-request-id: req-c352ce5c-f767-4788-8b35-3d4ecb83c3a1
Content-Type: application/json
Transfer-Encoding: chunked
```
The access token can then be used to call other openstack APIs e.g. compute, network, image etc.  For example we can use the generated to token to list the virtual machines that are deployed in the tenant as in the request below. Replace token with the token that you extracted from above and replace tenant-id with the tenant-id.
```
curl -H "Content-Type: application/json" -H "X-Auth-Token: token" https://api-jed1-vdc.bluvalt.com/compute/v2/tenant-id/servers ; echo
```

## Openstack CLI Client
The openstack CLI provides command line access to Openstack. You can install the latest version of openstack CLI using Python pip module
```
pip install python-openstackclient
```
In order to use the openstack CLI client, it is recommended to use environment variables stored in a file with your credentials. Keep these files secured as they'll contain sensitive information. Start by creating a file with the following contents depending on the datacenter that your tenant resides in.

### OpenRC file:
You can download rc file sample for RUH1 from [here](https://github.com/omermahgoub/openstack/blob/master/API/ruh1)

You can download rc file sample for RUH2 from [here](https://github.com/omermahgoub/openstack/blob/master/API/ruh2)

You can download rc file sample for JED1 from [here](https://github.com/omermahgoub/openstack/blob/master/API/jed1)

Next, you'll need to source the file before issuing commands. Supposing that the file is named openrc. You can use these commands to list the servers in your tenant.

```
source openrc
openstack server list
```
To create a new virtual machine using Openstack CLI commands, you can use the following command script

```
openstack server create --image image_id --flavor flavor_id --nic net-id=network_id VM_name
```
You can get the network, image and flavor IDs by calling the List command for each one. 
```
openstack flavor list;
openstack image list;
openstack network list;
```
For more information on using openstack CLI please refer to the the online [documentation](https://docs.openstack.org/ocata/user-guide/cli-cheat-sheet.html).
