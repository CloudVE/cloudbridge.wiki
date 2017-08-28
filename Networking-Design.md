All cloudbridge deployed VMs must be deployed into a particular subnet. Once a VM is deployed, cloudbridge's networking capabilities must address two common scenarios.

1. Allowing external access to a launched VM
   In the simplest scenario, a user may simply want to launch an instance and gain access to it. In a more complex scenario, a user may want to deploy VMS into several subnets, and deploy a gateway, [jump host](https://en.wikipedia.org/wiki/Jump_server) or [bastion host](https://en.wikipedia.org/wiki/Bastion_host) to access other VMs which are not directly connected to the internet. In the latter scenario, the gateway/jump host/bastion host will need to be contactable over the internet.

2. Secure access between subnets for n-tier applications
   In this second scenario, a multi-tier app may be deployed into several subnets depending on their tier. For example, consider the following scenario:
   * Tier 1/Subnet 1 - Web Server
     Needs to be externally accessible over the internet. However, in this particular scenario, the web server itself does not need access to the internet.
   * Tier 2/Subnet 2 - Application Server
     The Application server must only be able to communicate with the database server in Subnet 2, and receive communication from the Web Server in Subnet 1. However, we assume a special case here where the application server needs to access the internet.
   * Tier 3/Subnet 3 - Database Server
     The database server must only be able to receive incoming traffic from Tier 2, but must not be able to make outgoing traffic outside of its subnet.

### 1. Allowing external access to a launched VM

