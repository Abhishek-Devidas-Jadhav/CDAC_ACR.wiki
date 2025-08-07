Welcome to the CDAC_ACR wiki!
Here are steps to install this project
# Introduction
# Prerequisite
- OS: Debian based Linux distribution
- RAM (minimum): 
	- 16 GB (for server)
	- 8 GB (for client and backup_server) 
## Install (for all)
1. python-full
	```bash
	apt install python3-full
	```
	- Also use Python 3.10 or above since we use match-case statement
2. python-venv
	- Automatically installed if `python3-full` is installed.
	- To manually install (optional):
	```bash
	apt install python3.12-venv
	```
	- creating virtual environment
	```bash
	python -m venv /home/a/venv
	```
	- Command to activate virtual environment
	```bash
	source /home/a/venv/bin/activate
	```
	- For more info on python-venv visit: [https://docs.python.org/3/library/venv.html](https://docs.python.org/3/library/venv.html)
## Install for client
1. Python modules
	```bash
	pip install pyautogui pillow
	```
2. Install apt packges
	```bash
	apt install gnome-screenshot
	```
## Optional (for all)
1. Use hypervisor instead of real machines for simulation.
	- This project was done on KVM hypervisor, qemu emulator and Virt-Manager GUI
	- To install:
		```bash
		apt install virt-manager qemu-system-x86 libvirt-daemon-system bridge-utils
		```
	- For more information visit:
		- [https://virt-manager.org/](https://virt-manager.org/)
		- [https://www.qemu.org/](https://www.qemu.org/) 
2. Disable screen saver, auto locking and other power saving optimisations
	- Disable all screen saver and power saving optimisations at least on client where data is being recorded.
3. Assign static ip addresses to machines
	- To ensure consistent connection between machine assign them static ip address.
	- Example in this project we assigned static ip using virsh, a virtual machine management program. To assign static ip:
		- To find virtual network name
		```bash
		virsh net-list
		```
		- To find DHCP range of ip that could be assigned to virtual network
		```bash
		virsh net-dumpxml <network_name> | grep 'range'
		```
		- To find mac address of virtual machine
		```bash
		virsh dumpxml <vm-name> | grep 'mac'
		```
		- To edit virtual network
		```bash
		virsh net-edit <network_name>
		```
		- To assign static ip, append following below `<range>` section in `<dhcp>` section
		```bash
		<host mac='<vm_mac_address>' name='<vm_name>' ip='<vm_ip>'/>
		```
		- Restart the system. 
		- Here:
			- <network_name> is virtual network name
			- <vm_name> is virtual machine name
			- <network_name> is network name
			- <vm_mac_address> is mac address of virtual machine
			- <vm_ip> is static ip address of virtual machine

- test