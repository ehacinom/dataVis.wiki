See Employee Handbook doc for more instructions

# Managing Webapp + Website files
1. SSH into AWS server
2. run nginx -t to find nginx config file = webserver = thing that sets up server
3. open nginx config file
4. At bottom of file, look for include statement for config file
5. In directory /etc/nginx/sites-enabled: there are conf files for each website
6. In one of those files, there is a document describing how files and NGINX interact:
* files are at /home/ubuntu/* (editable files)
* symlink to /var/www/* and point server root there (where NGINX will look to run the site bc there's a mini-tunnel there to an uneditable version of the files)


# Adding Code
* Do not approve a pull request that you made - have someone else check over it first.
* When making a new branch to solve an issue, call it "ticket-#" where # is the number associated with the issue in the project.   Ex. Get one data vis working / #5 opened by Monica
* Delete branch when finished merges.




