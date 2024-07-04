**Assumptions**
* VM-1 will act as the MySQL master.
* VM-2 will act as the MySQL slave.
* Both VMs are running Linux (e.g., Ubuntu).

**Configure MySQL on VM-1 (Master)**

1. Install MySQL Server

If MySQL is not already installed on VM-1, install it:
`sudo apt update
sudo apt install mysql-server
`