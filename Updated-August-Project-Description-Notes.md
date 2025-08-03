## set up two virtual machines (one Windows and one Linux) in the same virtual network/subnet


### setup network security groups (firewalls in the cloud) 

### delete RDP inbound security rule to make our system vulnerable. 
### Do this for both the Windows Virtual Machine and the Linux Virtual Machine

* RDP port 3389 is exposed to the Internet. This is only recommended for testing. For production environments, we recommend using a VPN or private connection.
* SSH port 22 is exposed to the Internet. This is only recommended for testing. For production environments, we recommend using a VPN or private connection.
* MS SQL DB port 1433 is exposed to the Internet. We do not recommend exposing database ports to the Internet and suggest only exposing them to your front-end tier inside your virtual network.
* Oracle DB port 1521 is exposed to the Internet. We do not recommend exposing database ports to the Internet and suggest only exposing them to your front-end tier inside your virtual network.
* Mysql DB port 3306 is exposed to the Internet. We do not recommend exposing database ports to the Internet and suggest only exposing them to your front-end tier inside your virtual network.
* Postgres DB port 5432 is exposed to the Internet. We do not recommend exposing database ports to the Internet and suggest only exposing them to your front-end tier inside your virtual network.

### We then add an inbound security rule that dangerously allows any inbound traffic

## Inbound security rules control which incoming traffic can reach your cloud resources. They are essential for securing Azure VMs and services by enforcing only the access you specifically permit.

