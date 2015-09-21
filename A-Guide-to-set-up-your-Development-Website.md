1. Get (XAMPP by ApacheFriends)[https://www.apachefriends.org/index.html]
1. Add the line `Include [choose-a-path-to]/voluntaryist.conf` to the httpd.conf file (usually under xampp/apache/conf)
1. Save the code shown below in the location you `Include`d
4. Run xampp-control (you may need to right-click and do "Run as Administrator" on Windows) to start Apache.
1. (TBD)Install wordpress and get the latest DB from Github.
``` XML
<VirtualHost test.voluntaryist.com>
    ServerName   test.voluntaryist.com
    ServerAlias  voluntaryist.com

    DocumentRoot /htdocs/voluntaryist.com
    
    DirectoryIndex index.php index.html
    
    <Directory "/htdocs/voluntaryist.com/">
        Options +ExecCGI
        AllowOverride All
    </Directory>
</VirtualHost>
```