##### Problem

You can not run shell scripts or invoke commands, as in my case happened to CakePHP to run `bin/cake`, getting the message 'permission denied`.

##### Solution

Change the user to running Apache.    
Edit the file `/etc/apache2/envvars` and change the lines:

`export APACHE_RUN_USER = www-data`   
`export APACHE_RUN_GROUP = www-data`   

to

`export APACHE_RUN_USER = vagrant`   
`export APACHE_RUN_GROUP = vagrant`   

This makes Apache to run with the user `vagrant`, the same that is connected via SSH.   
Do not forget to restart Apache with `sudo service apache2 restart`