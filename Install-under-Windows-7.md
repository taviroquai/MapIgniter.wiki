### STEP 1: INSTALL MAPSERVER

1. download MS4W .zip package from http://www.maptools.org/ms4w/

2. unzip and copy the ms4w folder to c:

3. run cmd.exe as Asministrator

4. from the command line cd to c:\ms4w and run apache-install.bat (if firewall asks access, allow)

5. Go to a browser and enter: http://localhost/cgi-bin/mapserv.exe?

If comes up the mapserver message (No query information to decode. QUERY_STRING is set, but empty.) then mapserver is installed

### STEP 2. Add APC extension to PHP

6. From http://dev.freshsite.pl/php-accelerators/apc.html, download the APC 3.1.9 for PHP 5.4 vc9 (Win7/2008) .zip file

7. Extract and move the .dll file to /ms4w/Apache/php/ext

8. Update /ms4w/Apache/cgi-bin/php.ini to include the extension you have just downloaded (verify the correct filename!)

### STEP 3. ENABLE MOD_REWRITE ON APACHE

9. Edit /ms4w/Apache/conf/httpd.conf

10. uncomment module rewrite (use search its faster)

11. Under <Directory "/ms4w/Apache/htdocs"> set AllowOverride All

12. Save. Run /ms4w/apache_restart.bat to restart Apache

### STEP 4: INSTALL POSTGIS

13. download postgresql-9.2.1-1-windows.exe from http://get.enterprisedb.com/postgresql/postgresql-9.2.1-1-windows.exe

14. run postgresql-9.2.1-1-windows.exe to start install

15. at the end, check to run StackBuilder

16. choose which Postgres version (the last one you've just installed)

17. From the select appplications step, select Categories => Spatial Extensions => Postgis 2.0

18. When starts Postgis installation just follow the steps (enter postgres, password and port previously selected)

19. Go to Start => pgAdmin open Postgres connection to check if its correctly installed

### STEP 5: ADD mapigniter user and databases

20. Open pgadmin

21. Create a new user called "mapigniter" with password "postgres"

22. Create a new database called "mapigniter"

23. Create a new database called "mapigniterdata", choose from template "template_postgis" and give SELECT permission to public on table **spatial_ref_sys**. IMPORTANT: check that _mapigniter_ user can access to geometry_columns view.

### STEP 6: INSTALL MAPIGNITER

24. Download Mapigniter from http://mapigniter.com/mapigniter.zip and extract it

25. Move mapigniter folder to c:\ms4w\Apache\htdocs\

### STEP 7. CONFIGURE EVERYTHING!

26. Edit mapigniter/index.php and change to full paths the following:

$system_path = '/ms4w/Apache/htdocs/mapigniter/system';

$application_folder = '/ms4w/Apache/htdocs/mapigniter/application';

27. Edit mapigniter/application/config/config.php and change the following lines (at the end of file)

$config['private_data_path'] = '/ms4w/Apache/htdocs/mapigniter/data/';

$config['public_data_path'] = '/ms4w/Apache/htdocs/mapigniter/web/data/';

$config['mapserver_path'] = '/ms4w/Apache/cgi-bin/mapserv.exe';

$config['mapserver_cgi'] = 'http://localhost/cgi-bin/mapserv.exe?';

$config['ticket_email_origin'] = 'user@domain.pt';

$config['ticket_email_name'] = 'MapIgniter';

$config['ticket_email_subject'] = 'MapIgniter';

28. Edit mapigniter/application/controllers/admin/install.php and change line 53 to psql full windows path like:

$cmd = '/"Program Files"/PostgreSQL/9.2/bin/psql --version';

### STEP 8: Start Mapigniter

29. Open in your browser http://localhost/mapigniter

30. Check if all items are blue

31. Click "Install" to install the databases (wait a while)

32. Now, scroll down and click to go to the Homepage. Done!


### PROBLEMS

If you are facing error 500 from apache, disable PHP APC for now:

1. edit /ms4w/Apache/cgi-bin/php.ini and comment the line extension=php_apc.so

2. restart Apache

3. edit mapigniter/application/controllers/mapserver.php and comment lines 62 to 83 and lines 97,98.

To use **import** feature, edit mapigniter/models/database/postgis.php

Enter full path to _psql_ and _shp2pgsql_ on lines 690 and 693

On **Postgis 2.0**, edit mapigniter/application/models/database/postgis_model.php
Remove lines 151 to 155 and add:

    // Drop Geometry Column
    $sql = "SELECT DropGeometryColumn ('public', '{$table->name}', 'the_geom')";
    $result = $this->database_model->exec($sql);
    // Add Geometry Column
    $sql = "SELECT AddGeometryColumn ('public', '{$table->name}', 'the_geom', {$table->srid}, '{$table->type}', 2)";
    $result = $this->database_model->exec($sql);
