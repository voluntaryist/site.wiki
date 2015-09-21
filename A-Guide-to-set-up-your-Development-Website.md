1. Get XAMPP by ApacheFriends
1. Add the line `Include [choose-a-path-to]/voluntaryist.conf` to the httpd.conf file (usually under xampp/apache/conf)
1. Save the following code in the location you `Include`d:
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