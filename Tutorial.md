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

Make sure a group is defined for allowing file state updates (see below).  

Assuming vhost is set correctly and a blog or equivalent group is in place, demo can be created thusly

    $ cd /public/mytake/mt
    
    $ sh mytake/setup/demo1.sh -mb /public/Mobile-Detect -md /public/php-markdown -wg blog
    
      [ now try to browse to http://mt.local.zaptech.org/
        or whatever custom URL your vhost is set to honor ]

OR
    
    $ cd /public/mytake/mt
    
    $ sh mytake/setup/demo1.sh -wg webapp -bg /public/mytake/mt/bog \
      -mb /public/mytake/mt/mytake/vendor/mobiledetect/mobiledetectlib \
      -md /public/mytake /mt/mytake/vendor/michelf/php-markdown \
      -mt /public/mytake/mt/mytake
    
      [ another example, this one assumes PHP composer helped
        resolve Mobile Detect and Markdown dependencies ]

Blog Group

Web server / PHP will need to modify state files in the special bog directory typically placed outside the vhost directory.  **demo1.sh** assumes there is a group **blog**.  The special group is needed to be able to **demo1.sh** as non-root user.  Otherwise the script will leave a file store that will not allow state file updates.  The **blog** group needs to include at least the **apache** user, current user running the script, any other users that may need to maintain state files.  A different group can be specified with -wg parameter.

    $ cat /etc/group | grep blog
    
      blog:x:1004:rickatech,apache

Root user commands to create a blog group

    # groupadd blog
    
    # usermod -a -G mytake0 rickatech
    
    # usermod -a -G mytake0 apache
    
    # cat /etc/group | grep blog
    
      blog:x:1005:rickatech,apache

Before the above group will be recognized, may need to restart apache, and the non-root user needs to log out and log back in.

System Dependencies

* php 5.4
* php-gd
* mcrypt - this is problematic as it has been deprecated and will require using [EPEL](https://stackoverflow.com/questions/17109818/install-php-mcrypt-on-centos-6#18553415) external packages.  Considering switching to crypt in the future.
* Mobile Detect
* php-markdown

Email

New account activation requires an email address.  Make sure your vhost is on a server that can send email externally.  If you are attempting this from a residential / free ISP, outbound port 25 may be blocked.  If so contact the ISP or migrate your setup to a network that will allow outbound email.  Another alternative is to get a free low volume account with [sendgrid](https://sendgrid.com/docs/Integrate/Mail_Servers/sendmail.html) or other email provider and set your outbound email service SMARTHOST accordingly.

    $ dig MX gmail.com

      gmail-smtp-in.l.google.com
    
    $ telnet gmail-smtp-in.l.google.com 25
    
      Connected to gmail-smtp-in.l.google.com.
      ...

      telnet> q

Recently Broken

* On CentOS 7, the profile image is corrupt after account registration using the demo1.sh demo setup.
* mcrypt is deprecated, need to find a native, support replacement