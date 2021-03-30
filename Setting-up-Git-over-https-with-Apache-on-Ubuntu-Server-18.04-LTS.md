First get a sudo root shell, aren't you tired of writing sudo in front of every command? ;)

    jbilander@apollo:~$ sudo -s
    [sudo] password for jbilander:
    root@apollo:~#

Install Git (if not installed already):

    root@apollo:~# apt install git
    Reading package lists... Done
    Building dependency tree
    Reading state information... Done
    git is already the newest version (1:2.17.1-1ubuntu0.4).
    0 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.

Find location of **git-http-backend** on our system by searching for it:

    root@apollo:~# find / -name git-http-backend
    /usr/lib/git-core/git-http-backend

Now, in order for the **git-http-backend** to work properly with Apache we need to enable these modules: **mod_cgi**, **mod_alias**, and **mod_env**. On my system _mod_alias_ and _mod_env_ were already enabled by default, you can check your system with (_apachectl -M_), so I only needed to enable _mod_cgi_:

    root@apollo:~# a2enmod cgi
    Enabling module cgi.
    To activate the new configuration, you need to run:
      systemctl restart apache2

For security purposes, it is generally a good practice to execute CGI-scripts as a different user than the web server user, hence we create the unprivileged user and group called git, we will also install and make use of the apache2 suexec package:

First, create a git group:

    root@apollo:~# groupadd git

You can easily restrict the git user to only do Git activities with a limited shell tool called _git-shell_ that comes with Git. If you set this as your git user’s login shell, then the git user can’t have normal shell access to your server. To use this, specify git-shell instead of bash or csh for your user’s login shell. To do so, you must first add git-shell to _/etc/shells_ if it’s not in there already:

Check available shells:

    root@apollo:~# more /etc/shells
    # /etc/shells: valid login shells
    /bin/sh
    /bin/bash
    /bin/rbash
    /bin/dash
    /usr/bin/tmux
    /usr/bin/screen

Find out the path to git-shell:

    root@apollo:~# find / -name git-shell
    /usr/bin/git-shell
    /usr/lib/git-core/git-shell

Ok, now add _/usr/bin/git-shell_ to _/etc/shells_, I use vi to edit and save...the file should now look like this:

    root@apollo:~# more /etc/shells
    # /etc/shells: valid login shells
    /bin/sh
    /bin/bash
    /bin/rbash
    /bin/dash
    /usr/bin/tmux
    /usr/bin/screen
    /usr/bin/git-shell

Now create a home directory for the git user at _/opt/git_:

    root@apollo:~# cd /opt/
    root@apollo:/opt# mkdir git

Now create a git user. We’ll make this user a member of the git group, with a home directory of _/opt/git_, and with a shell of _/usr/bin/git-shell_:

    root@apollo:/opt# useradd -s /usr/bin/git-shell -g git -d /opt/git git

Make the git user and group the owner of the /opt/git folder:

    root@apollo:/opt# chown git:git git/

Now, I’ve decided to use a subdomain called git with my domain so that the url will look similar to this: https://git.example.com/repos  For this to work I need to add a subdomain record to my DNS-configuration. I will use a CNAME-record for this. With the host-command I can now verify that the new record does resolve in dns:

    root@apollo:/opt# host -t CNAME git.creang.com
    git.creang.com is an alias for creang.com.

Now, let’s set up a VirtualHost in Apache for this subdomain:

    root@apollo:/opt# vi /etc/apache2/sites-enabled/vhosts-default.conf

    <IfModule mod_ssl.c>
            <VirtualHost *:443>
                    ServerName git.creang.com
                    DocumentRoot /opt/git
                    ErrorLog ${APACHE_LOG_DIR}/error.log
                    CustomLog ${APACHE_LOG_DIR}/access.log combined
                    <Directory /opt/git>
                            Options ExecCGI Indexes FollowSymLinks
                            AllowOverride All
                            Require all granted
                    </Directory>
                    SSLEngine on
                    SSLCertificateFile /etc/apache2/ssl-stuff/MyCert.crt
                    SSLCertificateKeyFile /etc/apache2/ssl-stuff/MyKey.key
                    <Location />
                            AuthType Basic
                            AuthName "Private Git Access"
                            AuthUserFile /opt/git/.htpasswd
                            Require valid-user
                    </Location>
                    ScriptAlias /repos /var/www/sbin/git-http-backend-wrapper
                    SuexecUserGroup git git
            </VirtualHost>
    </IfModule>

Since _SSLCertificateChainFile_ is deprecated for Apache 2.4.8 and later, I appended the CA_bundle.crt to my signed crt. 

    root@apollo:/etc/apache2/ssl-stuff# cat Comodo_CA_bundle.crt >> MyCert.crt

My Certificate (MyCert.crt) is a signed multi-domain cert that I bought and it has my git-subdomain url in it. You can verify yours with a command similar to this:

    root@apollo:/etc/apache2/ssl-stuff# openssl x509 -in MyCert.crt -text -noout

Should show something like this:

    ...
    X509v3 Subject Alternative Name:
        DNS:www.creang.com, DNS:creang.com, DNS:git.creang.com


Now install apache2-suexec:

    root@apollo:/opt# apt-get install apache2-suexec-pristine

    Reading package lists... Done
    Building dependency tree
    Reading state information... Done
    The following NEW packages will be installed:
      apache2-suexec-pristine
    0 upgraded, 1 newly installed, 0 to remove and 4 not upgraded.
    Need to get 13.9 kB of archives.
    After this operation, 130 kB of additional disk space will be used.
    Get:1 http://archive.ubuntu.com/ubuntu bionic-updates/universe amd64 apache2-suexec-pristine amd64 2.4.29-1ubuntu4.5 [13.9 kB]
    Fetched 13.9 kB in 0s (110 kB/s)
    Selecting previously unselected package apache2-suexec-pristine.
    (Reading database ... 104023 files and directories currently installed.)
    Preparing to unpack .../apache2-suexec-pristine_2.4.29-1ubuntu4.5_amd64.deb ...
    Unpacking apache2-suexec-pristine (2.4.29-1ubuntu4.5) ...
    Setting up apache2-suexec-pristine (2.4.29-1ubuntu4.5) ...
    update-alternatives: using /usr/lib/apache2/suexec-pristine to provide /usr/lib/apache2/suexec (suexec) in auto mode
    Processing triggers for man-db (2.8.3-2ubuntu0.1) ...

Enable suEXEC Support so that the git user and group can be used when running the CGI-Script:

    root@apollo:/opt# a2enmod suexec
    Enabling module suexec.
    To activate the new configuration, you need to run:
      systemctl restart apache2

To work with the SuExec security model a wrapper script needs to be created that configures the environment when SuExec executes the script. The script simply sets the correct env-variables and calls git-http-backend.

    root@apollo:/opt# cd /var/www/
    root@apollo:/var/www# mkdir sbin
    root@apollo:/var/www# vi sbin/git-http-backend-wrapper

    #!/bin/sh
    export GIT_HTTP_EXPORT_ALL=true
    exec /usr/lib/git-core/git-http-backend

Change owner to git user and group on this folder and script and make it executable:

    root@apollo:/var/www# chown -R git:git sbin/
    root@apollo:/var/www# chmod 755 sbin/git-http-backend-wrapper

Now create the htpasswd-file. This will require the apache-utils package, install if not installed already:

    root@apollo:/var/www# apt install apache2-utils
    
    Reading package lists... Done
    Building dependency tree
    Reading state information... Done
    apache2-utils is already the newest version (2.4.29-1ubuntu4.5).
    apache2-utils set to manually installed.
    0 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.

Create the _.htpasswd_ file with a new basic-auth user, replace with your user, you can later add more users to this file should you want to:

    root@apollo:/var/www# htpasswd -c /opt/git/.htpasswd jbilander
    New password:
    Re-type new password:
    Adding password for user jbilander

Make the git user and group owner of this file:

    root@apollo:/var/www# chown git:git /opt/git/.htpasswd

Now let's create a repository in /opt/git

    root@apollo:/var/www# cd /opt/git/

    root@apollo:/opt/git# git init --bare --shared=group myProject
    Initialized empty shared Git repository in /opt/git/myProject/

Set the repo to http.receivepack true:

    root@apollo:/opt/git# cd myProject/
    root@apollo:/opt/git/myProject# git config --file config http.receivepack true

The config file will now look like this:

    root@apollo:/opt/git/myProject# more config
    [core]
            repositoryformatversion = 0
            filemode = true
            bare = true
            sharedrepository = 1
    [receive]
            denyNonFastforwards = true
    [http]
            receivepack = true

Set the git user and group as the owner, recursively, of this repo:

    root@apollo:/opt/git/myProject# cd ..
    root@apollo:/opt/git# chown -R git:git myProject/

Restart Apache:

    root@apollo:/var/www# systemctl restart apache2

Now let's access and clone this repo from a client over https. I will do this from the command line in Windows just to show how, you may prefer to use a gui client here like SmartGit:

    $ cd C:/Projects

    $ git.exe clone https://git.creang.com/repos/myProject myProjectA
    Cloning into 'myProjectA'...
    Username for 'https://git.creang.com': jbilander
    >>Password dialog window here<<
    warning: You appear to have cloned an empty repository.

I used another name here, _myProjectA_, for the client folder name just for instructional purposes. This folder is automatically created by git. If you want the same name as on the server-side just leave it out in the clone command. Please note, if you are using a self-signed-certificate you can ignore any warning with below config-setting on the client side, however turning off ssl-verification is a security risk and not recommended. Rather you should add your self-signed certificate to the trust store, I will not show how to do that here though.

    $ git config --global http.sslVerify false

Let’s try to add a new file and commit and push to the server repo:

    $ cd myProjectA

create a file and write something

    $ notepad test.txt

    $ git.exe add test.txt

    $ git.exe commit -m "a first commit"
    [master (root-commit) e9b3247] a first commit
     1 file changed, 1 insertion(+)
     create mode 100644 test.txt

 Push to the remote repository on the server:

    $ git.exe push origin master
    Username for 'https://git.creang.com': jbilander
    >>Password dialog window here<<
    Counting objects: 3, done.
    Writing objects: 100% (3/3), 215 bytes | 215.00 KiB/s, done.
    Total 3 (delta 0), reused 0 (delta 0)
    To https://git.creang.com/repos/myProject
     * [new branch]      master -> master

All done!!!