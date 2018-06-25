# Getting an HTML Page to Run on the Site
SSH into AWS server
run nginx -t to find nginx config file = webserver = thing that sets up server
open nginx config file
At bottom of file, look for include statement for config file
In directory /etc/nginx/sites-enabled: there are conf files for each website
In one of those files, there is a document describing how files and NGINX interact:
* files are at /home/ubuntu/* (editable files)
* symlink to /var/www/* and point server root there (where NGINX will look to run the site bc there's a mini-tunnel there to an uneditable version of the files)







