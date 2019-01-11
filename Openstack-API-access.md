
This document provides instructions on how to access Openstack API's for Bluvalt/ STC Cloud Virtual Datacenters. It is not intended for this document to be a reference guide for how to use Openstack API's, for these the reader is kindly instructed to consult Openstack API reference available online at [Openstack documentation](http://developer.openstack.org/api-guide/quick-start/index.html). The document will cover accessing the API using curl and openstack CLI.

## Accessing Openstack API's using curl
The first step to access Openstack APIs is to get an access token using the identity end point. This is done through issuing a POST request to the /tokens end point. Replace "your username", "your password" and "your openstack tenant name" with your corresponding credentials.

### RUH1
`curl -i  -H "Content-Type: application/json" -d '{"auth": {"passwordCredentials":{"username":"your username","password":"your password"},"tenantName":"your openstack tenant name"}}' https://api-ruh1-vdc.bluvalt.com/identity/v2.0/tokens ; echo`

Upon successful authentication the API will return a response which will contain the access token in JSON format. Below is a listing of the access element of the returned response.

The "token:id" field contains the access token that you can use to call other openstack APIs e.g. compute, network, image etc.  For example we can use the generated token to list the virtual machines that are deployed in the tenant as in the request below. Replace token with the token that you extracted from above and replace tenant-id with the tenant-id.

`curl -H "Content-Type: application/json" -H "X-Auth-Token: token" https://api-ruh1-vdc.bluvalt.com/compute/v2/tenant-id/servers ; echo`
### RUH2

### JED1



