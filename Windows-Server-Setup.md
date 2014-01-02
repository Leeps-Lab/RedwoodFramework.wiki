_For this guide, the install directory is assumed to be_ `C:\www\redwood\`

**1. Install Python**  
   * Download Python 2.7.3 for Windows from https://googledrive.com/host/0B-97c_xa0AumT2REUmNWWV96SEE/python-2.7.3.msi or http://www.python.org/download/
   * Run and install using all default settings.
   * Add `C:\Python27\` to Path environment variable
   * Add system environment variable: `PYTHONPATH=C:\www\redwood\`

**2. Install Apache**
   * Download Apache 2.2 from https://googledrive.com/host/0B-97c_xa0AumT2REUmNWWV96SEE/httpd-2.2.22-win32-x86-openssl-0.9.8t.msi or http://www.softpedia.com/dyn-postdownload.php?p=12027&t=3&i=1
   * Run and install using all default settings and the following inputs where required:
      * Network Domain: `localhost`
      * Server Name: `localhost`
      * Administrator's email address: any email address you would like to use.

**3. Install mod_wsgi**
   * Download mod_wsgi-win32-ap22py27-3.3.so from https://googledrive.com/host/0B-97c_xa0AumT2REUmNWWV96SEE/mod_wsgi-win32-ap22py27-3.3.so or http://code.google.com/p/modwsgi/downloads/list
   * Rename file to `mod_wsgi.so` and copy to `C:\Program Files\Apache Software Foundation\Apache2.2\modules`
   * Open `C:\Program Files\Apache Software Foundation\Apache2.2\conf\httpd.conf` and add the line:
     `LoadModule wsgi_module modules/mod_wsgi.so` at the end of the list of `LoadModule ...` lines.

**4. Install GoLang**
   * Download go1.0.3 from https://googledrive.com/host/0B-97c_xa0AumT2REUmNWWV96SEE/go1.1rc2.windows-386.msi or http://code.google.com/p/go/downloads/list
   * Run and install using all default settings.

**5. Install Redis**
   * Download Redis 2.4.6 from https://googledrive.com/host/0B-97c_xa0AumT2REUmNWWV96SEE/redis-2.4.6-setup-32-bit.exe or https://github.com/rgl/redis/downloads
   * Run and install using all default settings.

**6. Install Python-redis interface**
   * Download Python-redis-2.7.4 from https://googledrive.com/host/0B-97c_xa0AumT2REUmNWWV96SEE/andymccurdy-redis-py-2.7.4-7-g57f92d9.zip or http://kushal.fedorapeople.org/redispy/html/user/install.html
   * Unzip and navigate to folder in command prompt.
   * Run `> setup.py install`

**7. Copy Source**
   * Navigate to https://github.com/RedwoodAdmin/RedwoodFramework?source=c and click Download ZIP.
   * Extract the contents of the zip to `C:\www\redwood\`
   * Create empty file log.txt in `C:\www\redwood\`
   * Open `C:\Program Files\Apache Software Foundation\Apache2.2\conf\httpd.conf`, and change the `DocumentRoot` path to `C:/Users/User/Desktop/Projects/Redwood/www`
   (Also replace the path further down in the file where it says _This should be changed to whatever you set DocumentRoot to._)

**8. Apache Config**
   * Download http://leeps.ucsc.edu/redwood-wiki/raw-attachment/wiki/ServerSetup/apache.tar.gz
   * Unzip (with 7zip or something) to folder `C:\www\redwood\apache\`
   (Should contain 2 files: config.json and django.wsgi)
   * Modify C:\www\redwood\apache\django.wsgi:
   replace `/var/www` with `C:\Users\User\Desktop\Projects\Redwood\www`
   and `/var/www/redwood` with `C:\www\redwood\`
   * Modify C:\www\redwood\apache\config.json:
   Replace `/var/www/redwood/redwood.db` with `C:\www\redwood\redwood.db`
   and `/var/redwood/log.txt` with `C:\www\redwood\log.txt`

**9. Install Router**
   * Create directory `C:\www\redwood\go\src`
   * Create new folders:
     * redis-go  
       containing file redis.go from github.com/etherealmachine/redis-go
     * websocket  
       containing source files from
       http://code.google.com/p/go/source/browse/?repo=net#hg%2Fwebsocket
     * expecon-router  
       containing files copied from C:\www\redwood\expecon-router\

   * Create system environment variable: `GOPATH=C:\www\redwood\go\`
   * Modify C:\www\redwood\go\src\expecon-router\main.go:
   replace `code.google.com/p/go.net/websocket` with `websocket`
   and `github.com/etherealmachine/redis-go` with `redis-go`

   * In command prompt navigate to C:\www\redwood\go\src\expecon-router and run `>go install`
   * Double click `C:\www\redwood\go\bin\expecon-router.exe` and add exception to Windows firewall if prompted.
   * Create shortcut to `C:\www\redwood\go\bin\expecon-router.exe` in `C:\Users\User\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup`

**10.Apache Virtual Host**
   * Overwrite contents of `C:\Program Files\Apache Software Foundation\Apache2.2\conf\extra\httpd-vhosts.conf`
With:
   `<VirtualHost *:80>`  
      `ServerName redwood.example.com`  
      `ServerAdmin admin@example.com`  
      `WSGIScriptAlias / C:/www/redwood/apache/django.wsgi`  
      `Alias /static C:/www/redwood/static`  
   `</VirtualHost>`  
   * In `C:\Program Files\Apache Software Foundation\Apache2.2\conf\httpd.conf`, uncomment the line: `Include conf/extra/httpd-vhosts.conf`

**11.Install Django**
   * Download Django-1.4.2.tar.gz from https://www.djangoproject.com/download/
   * Untar using 7zip.
   * In command prompt, navigate to unzipped folder and run `>setup.py install`
   (This will install Django in your Python installation’s site-packages directory)

**12.Start**
   * Restart Apache
   * Start Redis service (service manager)
   * In command prompt navigate to C:\www\redwood\ and run:
   `>manage.py syncdb`
   `yes`
   `admin` (or any username you like)
   `admin@localhost.com`
   `password: ubcecon` (or any password you like)
   `>manage.py collectstatic`
   `Yes`

**Troubleshooting**
* Cannot open “localhost/admin” and apache error.log shows something like “no module urls”
     Solution: Try rebooting
* Clients can’t connect to server
    Try turning off windows firewall – if that works then need to create inbound rule to allow tcp connections on port 80.