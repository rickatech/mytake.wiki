Experimental

The phpunit branch now has work in progress sample application.  See the **tutorial.txt** file.  If all prerequisites are satisfied, **demo1.sh** script will enable a simple web application that supports registration, login, profile editing, password change, and a basic home page with teaser content.

Current demo projects expects [mobiledetect](https://github.com/serbanghita/Mobile-Detect) and [markdown](https://github.com/michelf/php-markdown) support libraries have been manually pulled down,  At some point a composer configuration will help manage these dependencies.

Example Virtual Host

For apache, a vhost setup like below should work.  Add custom logging, HTTPS, and other settings to taste.

    # mt-test.local`
    
    <Directory /public/mytake/mt/site>`
      #   AllowOverride All`
      Options Indexes FollowSymLinks`
      AllowOverride None`
      Require all granted`
    </Directory>`
    
    <VirtualHost *:80>`
      ServerName mt.local.zaptech.org`
      DocumentRoot /public/mytake/mt/site`
      [ other directives ... ]
    </VirtualHost>`

Assuming vhost is set correctly

    $ cd /public/mytake/mt
    
    $ sh mytake/setup/demo1.sh -mb /public/Mobile-Detect -md /public/php-markdown
    
      [ now try to browse to http://mt.local.zaptech.org/
        or whatever custom URL your vhost is set to honor ]

Blog Group

Web server / PHP will need to modify state files in the special bog directory typically placed outside the vhost directory.  **demo1.sh** assumes there is a group **blog**.  Without this the script likely will fail.  The **blog** group needs to include at least the **apache** user and any other users that may need to maintain state files.

    $ cat /etc/group | grep blog
    
      blog:x:1004:rickatech,apache
