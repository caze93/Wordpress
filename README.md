# projectone

## Description & Prerequisites
This is a guide on how to install Vagrant on Windows 11 and also installing Wordpress on your Vagrant VM with Ubuntu installed.

This guide also expects you to allready have installed a virtualization product and in this guide we will be using VirtualBox as our hypervisor

# Installing Vagrant
Install Vagrant for Windows by downloading the binary file from https://developer.hashicorp.com/vagrant/install

You will have to restart the machine for the changes to take place. Make sure the install was succesfull by opening PowerShell with administrator rights and type in the following:

```
$ vagrant

# You should get this output:

Usage: vagrant [options] <command> [<args>]

    -v, --version                    Print the version and exit.
    -h, --help                       Print this help.

```



## Create a Vagrant environment
Now it is time to create or directory where we will save our Vagrantfile and all config we do to our Vagrant environment.

Create a directory and move into it:

```
$ mkdir vagrant_getting_started

$ cd vagrant_getting_started

```
## Initalizing the Vagrant environment
We Initalizie the environment by specifing a box in this case its "hashicorp/bionic64" with the following commands:

```
$ vagrant init hashicorp/bionic64
```
This will create a Vagrantfile in your directory where you can make further adjustments to your environment config.

## Install a box
By default vagrant will add hashicorp/bionic64 as your box of choice in your Vagrantfile. But you can always add and install the box manually by typing:

```
$ vagrant box add hashicorp/bionic64
```

## Booting up the Vagrant VM
Now that we have created our project directory and installed our box, we can boot up the Vagrant VM with the following command:

```
$ vagrant up
```
You should now see that VirtualBox boots up your Vagrant VirtualMachine.

## SSH into the VirtualMachine
Now that your VirtualMachine is booted by VirtualBox you can ssh into the client with the following command in PowerShell:

```
$ vagrant ssh
```
Now you are inside of the VirtualMachine created by Vagrant! You can proceed to the next step of this guide which is installing Wordpress on the VirtualMachine. Pleaser refer to this link for any further help on how to use/config Vagrant:
https://developer.hashicorp.com/vagrant/tutorials/getting-started

# Installing Wordpress on you VirtualMachine
We will be following the steps given in this guide if you want to check them out by yourself in more detail:
https://ubuntu.com/tutorials/install-and-configure-wordpress#1-overview

## 1. Overview
Here is a overview of the installation process and also requirements needed to get the installation working. 

Note that even though the guide specifies that you need a computer running Ubuntu Server 20.04 LTS, and our VirtualMachine is running Ubuntu 18.04. It still works!

## 2. Installing Dependencies
To install PHP and Apache, use following command:

```
$ sudo apt update
$ sudo apt install apache2 \
                 ghostscript \
                 libapache2-mod-php \
                 mysql-server \
                 php \
                 php-bcmath \
                 php-curl \
                 php-imagick \
                 php-intl \
                 php-json \
                 php-mbstring \
                 php-mysql \
                 php-xml \
                 php-zip
```
## 3. Install WordPress
Create the installation directory and download the file from WordPress.org:

```
$ sudo mkdir -p /srv/www
$ sudo chown www-data: /srv/www
$ curl https://wordpress.org/latest.tar.gz | sudo -u www-data tar zx -C /srv/www

```

## 4. Configure Apache for WordPress
Create Apache site for WordPress.

1. Change directory into /etc/apache2/sites-available/

2. Create a file inside here with the following commands:

```
$ sudo touch wordpress.conf

```
3. Open the file with nano editor with the following commands:

```
$ sudo nano wordpress.conf

```
4. Insert the following text into the file:

```
<VirtualHost *:80>
    DocumentRoot /srv/www/wordpress
    <Directory /srv/www/wordpress>
        Options FollowSymLinks
        AllowOverride Limit Options FileInfo
        DirectoryIndex index.php
        Require all granted
    </Directory>
    <Directory /srv/www/wordpress/wp-content>
        Options FollowSymLinks
        Require all granted
    </Directory>
</VirtualHost>

```

5. Ctrl-X then Y then Enter to save the file. Now the file is created with the correct config text!

Enable the site with:

```
$ sudo a2ensite wordpress

```

Enable URL rewriting with:

```
$ sudo a2enmod rewrite

```

Disable the default “It Works” site with:

```
$ sudo a2dissite 000-default

```
Finally, reload apache2 to apply all these changes:

```
$ sudo service apache2 reload

```
## 5. Configure database
To configure WordPress, we need to create MySQL database. Let’s do it!

First of all we need to log in to MySQL as a root user to create our database with the following commands:

```
$ sudo mysql -u root

# This should be the follow up message:

Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 7
Server version: 5.7.20-0ubuntu0.16.04.1 (Ubuntu)

Copyright (c) 2000, 2017, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

# Notice here that we are now inside on MySQL to create and further configure our database.

mysql>

```
First off we are gonna create the database for wordpress with the following command:

```
mysql> CREATE DATABASE wordpress;
Query OK, 1 row affected (0,00 sec)

```
You will notice you get a confirmation message back that says:

```
Query OK, 1 row affected (0,00 sec)
```
If for some reason when applying the next sets of commands inside MySQL you get:

```
Query OK, 0 row affected (0,00 sec)
```
Dont worry! The configuration still takes place but for some reason you can get this confirmation back that 0 rows have been affected. To read up more on this please refer to Ubuntu or MySQL

Next step create a user:

```
mysql> CREATE USER wordpress@localhost IDENTIFIED BY '<your-password>';
```
I would strongly advice to just keep everything as default for starters, just so you get everything working. You can change passwords and config more later on when you have more experience.

Next step is to grant the default user wordpress@localhost
further authority inside MySQL:

```
mysql> GRANT SELECT,INSERT,UPDATE,DELETE,CREATE,DROP,ALTER
    -> ON wordpress.*
    -> TO wordpress@localhost;
```
Next step im not quite sure but we are following the linked guide, you can always read up further on this:
```
mysql> FLUSH PRIVILEGES;
```
and lastly we exit out of MySQL:
```
mysql> quit
```
Enable MySQL with:
```
sudo service mysql start
```
## 6. Configure WordPress to connect to the database
Now, let’s configure WordPress to use this database. First, copy the sample configuration file to wp-config.php:
```
sudo -u www-data cp /srv/www/wordpress/wp-config-sample.php /srv/www/wordpress/wp-config.php
```
Next, set the database credentials in the configuration file (do not replace database_name_here or username_here in the commands below. Do replace <your-password> with your database password.) but since we left the password as default in step 5, leave this as default:

```
sudo -u www-data sed -i 's/database_name_here/wordpress/' /srv/www/wordpress/wp-config.php
sudo -u www-data sed -i 's/username_here/wordpress/' /srv/www/wordpress/wp-config.php
sudo -u www-data sed -i 's/password_here/<your-password>/' /srv/www/wordpress/wp-config.php

```
Finally, in a terminal session open the configuration file in nano:

```
sudo -u www-data nano /srv/www/wordpress/wp-config.php

```

Find the following:
```
define( 'AUTH_KEY',         'put your unique phrase here' );
define( 'SECURE_AUTH_KEY',  'put your unique phrase here' );
define( 'LOGGED_IN_KEY',    'put your unique phrase here' );
define( 'NONCE_KEY',        'put your unique phrase here' );
define( 'AUTH_SALT',        'put your unique phrase here' );
define( 'SECURE_AUTH_SALT', 'put your unique phrase here' );
define( 'LOGGED_IN_SALT',   'put your unique phrase here' );
define( 'NONCE_SALT',       'put your unique phrase here' );
```
These lines should be replaced by the lines found on this page: https://api.wordpress.org/secret-key/1.1/salt/

Use ctrl-k to delete entire rows when your marker is there.
Save and close the configuration file by typing ctrl+x followed by y then enter.

## 7. Starting WordPress
Now you can try to open http://localhost/ in your browser. But the Wordpress site will not load if you have not configured your Vagrantfile to give your VM access to the localhost ports. Therefore you will have to move to your Vagrant project directory and open your Vagrantfile with a texteditor of your choice, Windows Notepad will work fine.

The file includes a lot of text that is not needed for this guide so i will only include the part that matters to get Wordpress working on http://localhost/. Scroll down in the text until you find this section:

```
  # Create a forwarded port mapping which allows access to a specific port
  # within the machine from a port on the host machine. In the example below,
  # accessing "localhost:8080" will access port 80 on the guest machine.
  # NOTE: This will enable public access to the opened port
  # config.vm.network "forwarded_port", guest: 80, host: 8080
```

Its the last row that we are interested in, to give access for the VM to use the localhost ports. So here you only need to remove the # so that it no longer is a comment but that it acutally applies the configuration, it should look like this:

```
  # Create a forwarded port mapping which allows access to a specific port
  # within the machine from a port on the host machine. In the example below,
  # accessing "localhost:8080" will access port 80 on the guest machine.
  # NOTE: This will enable public access to the opened port
  config.vm.network "forwarded_port", guest: 80, host: 8080
```
You can go ahead and save the file then close the texteditor. Now our configuration is complete and we can proceed and boot into Wordpress, if it still doesnt work make also sure your link is http and not https. You can also specify the exact port we configured in the previous step, like this http://localhost:8080

If every step has been followed correctly you should see the first page of WordPress which lets you choose your desired language. This concludes this guide on how to set up Wordpress on your Vagrant VM, for anymore information on how to actually use WordPress please refer to https://wordpress.com/

![](https://gitlab.com/teamdelux/projectone/-/raw/Resten_av_gruppen/Wordpress-greeting-screen.jpg?raw=true)

Now you are ready to use Wordpress within your own VM!











