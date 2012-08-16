Install Full System
=======================

Internet connection is required.

### Part 1 (optional): Install the operating system

1. Download **Ubuntu Server** from http://www.ubuntu.com/download/server

2. Create virtual machine in VirtualBox (give at least 1Gb RAM) and set the downloaded image in the optical drive virtual machine configuration

3. Enable PAE in the configuration: System => Processor Virtual Machine => check PAE

4. Start the machine and install Ubuntu Server. In this scenario we have selected the packages LAMP, and PostgreSQL. The created user **miadmin** with **miadmin** password.

5. When the installation finishes, restart the virtual machine

6. Enter the login

###Part 2: Use install script
Download install script from http://mapigniter.com/install_mapigniter.sh

Make it executable with
`sudo chmod +x install_mapigniter.sh`

Run as superuser
`sudo ./install_mapigniter.sh`

Yes, it will take some time depending on your system...

####See what is the IP of the virtual machine and open the browser http://ip-virtual-machine
If everything is correct should appear MapIgniter - System Requirements.

If there are problems, click Reinstall.
If the installation goes well, click to go to the homepage.

####To enter the administration area, click **Login** and enter your user name **admin** and password **admin**

Please report any problems to mafonso333 [at] gmail.com or open an issue in GitHub.

Thank you!