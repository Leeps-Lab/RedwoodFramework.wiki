1. Install Python  
   * Download Python 2.7.4 for Windows from `http://www.python.org/download/`
   * Add `C:\Python27\` to Path environment variable
   * Add system environment variable: PYTHONPATH=REDWOODHOME

2. Install Apache
   * Download httpd-2.2.22-win32-x86-openssl-0.9.8t.msi from http://www.softpedia.com/dyn-postdownload.php?p=12027&t=3&i=1
   * Install with all defaults

3. Install mod_wsgi
   * Download mod_wsgi-win32-ap22py27-3.3.so from http://code.google.com/p/modwsgi/downloads/list
   * Rename file to mod_wsgi.so and copy to C:\Program Files\Apache Software Foundation\Apache2.2\modules
   * Add the line: LoadModule wsgi_module modules/mod_wsgi.so
   to C:\Program Files\Apache Software Foundation\Apache2.2\conf\httpd.conf

4. Install GoLang
   * Download and install go1.0.3.windows-386.msi from http://code.google.com/p/go/downloads/list

5. Install Redis
   * Download and install redis-2.4.6-setup-32-bit.exe from https://github.com/rgl/redis/downloads

6. Install Python-redis interface
   * Download andymccurdy-redis-py-2.7.4-7-g57f92d9.zip from http://kushal.fedorapeople.org/redispy/
html/user/install.html
   * Unzip and navigate to folder in command prompt.
   * Run `> setup.py install`

7. Copy Source
   * Copy source code to REDWOODHOME
   * Create empty file log.txt in REDWOODHOME
   * In C:\Program Files\Apache Software Foundation\Apache2.2\conf\httpd.conf, set DocumentRoot to
   C:\Users\User\Desktop\Projects\Redwood\www
   (Also replace path further down in httpd.conf that should always be the same as DocumentRoot)

8. Apache Config
   * Download http://leeps.ucsc.edu/redwood-wiki/raw-attachment/wiki/ServerSetup/apache.tar.gz
   * Unzip (with 7zip or something) to folder REDWOODHOME\apache\
   (Should contain 2 files: config.json and django.wsgi)
   * Modify REDWOODHOME\apache\django.wsgi:
   replace `/var/www` with `C:\Users\User\Desktop\Projects\Redwood\www`
   and `/var/www/redwood` with `REDWOODHOME`
   * Modify REDWOODHOME \apache\config.json:
   Replace `/var/www/redwood/redwood.db` with `REDWOODHOME/redwood.db`
   and `/var/redwood/log.txt` with `REDWOODHOME/log.txt`

9. Install Router
   * Create directory REDWOODHOME\go\src
   * Add folders:
     * redis-go containing redis.go from github.com/etherealmachine/redis-go
     * websocket containing source from
       http://code.google.com/p/go/source/browse/?repo=net#hg%2Fwebsocket
     * expecon-router containing files copied from REDWOODHOME\expecon-router\
       Make sure files in REDWOODHOME\expecon-router\ are latest STABLE version

   * Create system environment variable: GOPATH= REDWOODHOME\go\
   * Modify REDWOODHOME\go\src\expecon-router\main.go:
   replace `code.google.com/p/go.net/websocket` with `websocket`
   and `github.com/etherealmachine/redis-go` with `redis-go`

   * In command prompt navigate to REDWOODHOME\go\src\expecon-router and run >go install
   * Double click `REDWOODHOME\go\bin\expecon-router.exe` and add exception to Windows firewall if prompted.
   * Create shortcut to `REDWOODHOME\go\bin\expecon-router.exe` in `C:\Users\User\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup`

10. Apache Virtual Host
   * Overwrite contents of `C:\Program Files\Apache Software Foundation\Apache2.2\conf\extra\httpd-vhosts.conf`
With:
   `<VirtualHost *:80>
     ServerName redwood.example.com
     ServerAdmin admin@example.com
     WSGIScriptAlias / REDWOODHOME/apache/django.wsgi
     Alias /static REDWOODHOME/static
   </VirtualHost>`
   * In `C:\Program Files\Apache Software Foundation\Apache2.2\conf\httpd.conf`, uncomment line: `Include conf/extra/httpd-vhosts.conf`

11. Install Django
   * Download Django-1.4.2.tar.gz from https://www.djangoproject.com/download/
   * Untar using 7zip.
   * In command prompt, navigate to unzipped folder and run `>setup.py install`
   (This will install Django in your Python installation’s site-packages directory)

12. Start
   * Restart Apache
   * Start Redis service (service manager)
   * In command prompt navigate to REDWOODHOME and run:
   `>manage.py syncdb`
   `yes`
   `admin` (or any username you like)
   `admin@localhost.com`
   `password: ubcecon` (or any password you like)
   `>manage.py collectstatic`
   `Yes`

* Troubleshooting
* * Cannot open “localhost/admin” and apache error.log shows something like “no module urls”
     Solution: Try rebooting
* * Clients can’t connect to server
    Try turning off windows firewall – if that works then need to create inbound rule to allow tcp connections on port 80.