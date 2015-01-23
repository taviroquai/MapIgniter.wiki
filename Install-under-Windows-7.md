### STEP 1: INSTALL MAPSERVER

1. download MS4W .zip package from http://www.maptools.org/ms4w/

2. unzip and copy the ms4w folder to c:

3. run cmd.exe as Asministrator

4. from the command line cd to c:\ms4w and run apache-install.bat (if firewall asks access, allow)

5. Go to a browser and enter: http://localhost/cgi-bin/mapserv.exe?

If comes up the mapserver message (No query information to decode. QUERY_STRING is set, but empty.) then mapserver is installed

### STEP 2. ENABLE MOD_REWRITE ON APACHE

9. Edit /ms4w/Apache/conf/httpd.conf

10. uncomment module rewrite (use search its faster)

11. Under <Directory "/ms4w/Apache/htdocs"> set AllowOverride All

12. Save. Run /ms4w/apache_restart.bat to restart Apache

### STEP 3: INSTALL POSTGIS

13. download postgresql-9.2.1-1-windows.exe from http://get.enterprisedb.com/postgresql/postgresql-9.2.1-1-windows.exe

14. run postgresql-9.2.1-1-windows.exe to start install

15. at the end, check to run StackBuilder

16. choose which Postgres version (the last one you've just installed)

17. From the select appplications step, select Categories => Spatial Extensions => Postgis 2.0

18. When starts Postgis installation just follow the steps (enter postgres, password and port previously selected)

19. Go to Start => pgAdmin open Postgres connection to check if its correctly installed

### STEP 4: ADD mapigniter user and databases

20. Open pgadmin

21. Create a new user called "mapigniter" with password "postgres"

22. Create a new database called "mapigniter"

23. Create a new database called "mapigniterdata", choose from template "template_postgis" and give SELECT permission to public on table **spatial_ref_sys**. IMPORTANT: check that _mapigniter_ user can access to geometry_columns view.

### STEP 5: INSTALL MAPIGNITER

24. Download Mapigniter from http://mapigniter.com/wiki/mod/download/mapigniter11.zip and extract it

25. Move mapigniter folder to c:\ms4w\Apache\htdocs\

26. Open command line cmd.exe as administrator

27. cd c:\ms4w

28. run setenv.bat

26. cd c:\ms4w\Apache\htdocs\mapigniter

27. c:\ms4w\tools\php.exe composer.phar install

### STEP 6: OPEN MAPIGNITER IN BROWSER

26. Open http://localhost/mapigniter
