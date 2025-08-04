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

## 1. TCP (Transmission Control Protocol)
* Connection-oriented: Establishes a connection before transmitting data.
* Reliable: Ensures all data arrives, in order, and retransmits if something is lost.
* Used for: Web browsing (HTTP/HTTPS), email (SMTP/IMAP/POP3), SSH, RDP, FTP, etc.
* Speed: Slightly slower due to reliability features like error checking, flow control, and acknowledgements.
* When to use: For applications where accuracy is more important than speed—like transferring files, logging into remote servers, or database communication.
* Example ports: 22 (SSH), 3389 (RDP), 80/443 (HTTP/HTTPS).

## 2. UDP (User Datagram Protocol)
* Connectionless: No “handshake” before sending data.
* Unreliable: No guarantee data will arrive, arrive in order, or even arrive at all. No automatic retransmission of lost packets.
* Fast and lightweight.
* Used for: Streaming media, online gaming, DNS lookups, VoIP phone calls.
* When to use: For time-sensitive applications where speed is more important than reliability—like live video, voice, or games.
* Example ports: 53 (DNS), 67/68 (DHCP), 123 (NTP)

### SSH stands for Secure Shell. It is a network protocol that allows you to securely connect to and control remote computers—like your Azure virtual machine—over the internet. Here’s an overview to clarify what SSH is and why you might delete its rule:
* SSH lets you securely log into your VM over the internet using port 22.
* Leaving SSH open makes your VM a target for hackers and automated attacks.
* Deleting the SSH rule or restricting it to only trusted sources is a security best practice—minimizing your VM’s risk of compromise.

<img width="815" height="628" alt="image" src="https://github.com/user-attachments/assets/e54febc8-c9ae-48bf-8c8b-268f1ffd71e7" />

sql server to send logs to our windows event viewer which we can export to our log analytics and to our siem 


<img width="1650" height="1039" alt="image" src="https://github.com/user-attachments/assets/1e927922-aacd-4dfb-8368-9d8317593836" />


We have now created our sql database, and now we want to log all login attempts (first through event viewer)

<img width="970" height="680" alt="image" src="https://github.com/user-attachments/assets/78f78ae9-b138-4ab8-b447-7c40cd852b35" />




Setting up the Linux VM

Pinging 172.206.114.21 with 32 bytes of data:
Reply from 172.206.114.21: bytes=32 time=27ms TTL=46
Reply from 172.206.114.21: bytes=32 time=23ms TTL=46
Reply from 172.206.114.21: bytes=32 time=28ms TTL=46
Reply from 172.206.114.21: bytes=32 time=30ms TTL=46

Ping statistics for 172.206.114.21:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 23ms, Maximum = 30ms, Average = 27ms

C:\Users\rhaque34>ssh labuser@172.206.114.21
The authenticity of host '172.206.114.21 (172.206.114.21)' can't be established.
ED25519 key fingerprint is SHA256:EShAVWOLBKqex5GQCu8rN8LQOIV6unyNFXIvtlrKQT0.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '172.206.114.21' (ED25519) to the list of known hosts.
labuser@172.206.114.21's password:
Welcome to Ubuntu 24.04.2 LTS (GNU/Linux 6.11.0-1018-azure x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Mon Aug  4 17:58:36 UTC 2025

  System load:  0.06              Processes:             137
  Usage of /:   5.5% of 28.02GB   Users logged in:       0
  Memory usage: 2%                IPv4 address for eth0: 10.0.0.5
  Swap usage:   0%

Expanded Security Maintenance for Applications is not enabled.

0 updates can be applied immediately.

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status


The list of available updates is more than a week old.
To check for new updates run: sudo apt update


The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.