Virtual Machine Cenario
=======================

Some of the instructions described in this scenario may be used for other scenarios such as a personal computer installed with Ubuntu.

Internet connection is required.

The following paths described below are not mandatory.

### Part 1 (optional): Install the operating system

1. Download **Ubuntu Server** from http://www.ubuntu.com/download/server

2. Create virtual machine in VirtualBox (give at least 1Gb RAM) and set the downloaded image in the optical drive virtual machine configuration

3. Enable PAE in the configuration: System => Processor Virtual Machine => check PAE

4. Start the machine and install Ubuntu Server. In this scenario we have selected the packages LAMP, and PostgreSQL. The created user **miadmin** with **miadmin** password.

5. When the installation finishes, restart the virtual machine

6. Enter the login

###Part 2 (optional): Installing and configuring the system requirements software

####To install **MapServer** and **PostGIS** run the following commands:

`sudo apt-get update`

`sudo apt-get install python-software-properties`

`sudo add-apt-repository ppa:ubuntugis/ppa`

`sudo apt-get update`

`sudo apt-get install cgi-mapserver`

`sudo apt-get install postgresql-9.1-postgis`

`sudo apt-get install php5-pgsql php5-curl php5-gd php-apc`

`sudo apt-get install unzip`

`sudo su`

`wget http://getcomposer.org/installer`

`php installer`

`mv composer.phar /usr/local/bin/composer`

`exit`

####To set the password _postgres_ for the postgres user run:

`sudo -u postgres psql template1`

`\password postgres`

`\q`

####Activate Apache **mod_rewrite**

`sudo a2enmod rewrite`

#####Make sure that in the configuration file /etc/apache2/sites-available/default give Options or All to allow .htaccess override **AllowOverride** to /var/www:

`AllowOverride All`

`sudo service apache2 restart`

###Part 3: Install MapIgniter

####To create the database **mapigniter** (application database) run the following commands:

`sudo su postgres`

`createdb -U postgres -E UTF8 mapigniter`

`createlang -d mapigniter plpgsql`

`psql -U postgres -d mapigniter -f /usr/share/postgresql/9.1/contrib/postgis-1.5/postgis.sql`

`psql -U postgres -d mapigniter -f /usr/share/postgresql/9.1/contrib/postgis-1.5/spatial_ref_sys.sql`

`exit`

(Repeat the previous step to create the database **mapigniterdata** (user data))

####To install **MapIgniter** run the following:

`cd ~`

`wget -O mapigniter.zip https://github.com/taviroquai/MapIgniter/zipball/master`

`unzip mapigniter.zip`

`mv taviroquai-MapIgniter-* mapigniter`

`rm mapigniter.zip`

####To install **CodeIgniter** run the following commands:

`cd ~`

`wget -O codeigniter.zip http://codeigniter.com/download.php`

`unzip codeigniter.zip`

`cp -R CodeIgniter_2.1.2/system mapigniter`

`rm codeigniter.zip`

####The **web** folder should be moved to /var/www, as the **index.dist.php** and **htaccess.dist**:

`sudo mv mapigniter/web /var/www`

`sudo mv mapigniter/index.dist.php /var/www/index.php`

`sudo mv mapigniter/htaccess.dist /var/www/.htaccess`

`sudo mv /var/www/index.html /var/www/_index.html`

####To configure **MapIgniter** start to copy the distribution files. Contains configuration for this installation only.

`cd ~`

`mv mapigniter/application/config/config.dist.php mapigniter/application/config/config.php`

`mv mapigniter/application/config/database.dist.php mapigniter/application/config/database.php`

NOTE: you may have to change some parameters in these files, be aware.

####Create the **data** folders and give write permissions to the user **www-data**:

`cd ~`

`mv mapigniter/data.dist mapigniter/data`

`sudo chown -R www-data mapigniter/data`

`sudo mkdir /var/www/web/data`

`sudo mkdir /var/www/web/data/tmp`

`sudo chown -R www-data /var/www/web/data`

####Install **third-party packages** that are not included

`cd ~/mapigniter/application/third_party`

`composer install`

`sudo su`

`cd /var/www/web/js`

`composer install`

`exit`

####See what is the IP of the virtual machine and open the browser http://ip-virtual-machine
If everything is correct should appear MapIgniter - System Requirements.

If there are problems, click Reinstall.
If the installation goes well, click to go to the homepage.

####To enter the administration area, click **Login** and enter your user name **admin** and password **admin**

Please report any problems to mafonso333 [at] gmail.com or open an issue in GitHub.

Thank you!