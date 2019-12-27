The testing of running the application factory application in a Windows environment was done using Windows 10 running
in a VirtualBox virtual machine.  The user involved had administration access.  The exercise was done to identify any
application issues when running in Windows as a precursor to running the application using IIS.  

The setup of a Windows 10 machine consisted of four configuration areas:

1. VirtualBox virtual machine 
2. Services REST API  
  2a. Postgresql Database
3. Vue Web Application

# VirtualBox Virtual Machine
The Windows 10 appliance was setup using an existing Windows 10 VM and the steps to create a Windows VM will not be 
covered here.

### Networking
Two way access is necessary between the Host machine and the guest (Windows) machine so that the browser can be run in 
the host machine accessing the Vue and Services applications on the guest machine while also allowing the guest
machine's service application to access a Postgres database running on the host.  Doing this simulated the Postgres
database running on a separate server and allowed the re-use of application data without the need to configure another
Postgres database.

The two way communication was setup by defining the VM's network with the host machine.  The VM was connected to a 
host-only network adpator for communication between the host and guest machines and a NAT adaptor for Internet access. 
#### Host-only Network
This was created when the Windows VM was created, but can be checked by selection File/Host Network Manager from the 
VirtualBox toolbar.  The 'vboxnet0' adaptor was set to the following:
[[/images/environment-configs/virtualbox/host-only network.png|Host-only Network]]
#### Windows virtual machine
Two 'Adaptors' are configured on the guest machine using the Settings dialog and going to the Network tab.
[[/images/environment-configs/virtualbox/guest-adapter1.png|Guest Adaptor 1]]
[[/images/environment-configs/virtualbox/guest-adapter2.png|Guest Adaptor 2]]


# Services REST API

# Postgresql Database

# Vue Web Application

