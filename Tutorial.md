Experimental

The phpunit branch now has work in progress sample application.  See the tutorial.txt file.  If all prerequisites are satisfied, demo1.sh script will enable a simple web application that supports registration, login, profile editing, password change, and a basic home page with teaser content.

Current demo projects expect mobiledetect and markdown support libraries have been manually pulled down,  At some point a composer configuration will help manage these dependencies.



`# mt-test.local`

`<Directory /public/mytake/mt/site>`
`#   AllowOverride All`
    `Options Indexes FollowSymLinks`
    `AllowOverride None`
    `Require all granted`
`</Directory>`

`<VirtualHost *:80>`
    `ServerName mt.local.zaptech.org`
    `DocumentRoot /public/mytake/mt/site`
    `ErrorLog    /var/log/httpd-alt/mytake/mt.local_error_log`
    `TransferLog /var/log/httpd-alt/mytake/mt.local_access_log`
    `CustomLog   /var/log/httpd-alt/mytake/mt.lcoal_request_log \`
    `"%t %h %{SSL_PROTOCOL}x %{SSL_CIPHER}x \"%r\" %b"`
`</VirtualHost>`

