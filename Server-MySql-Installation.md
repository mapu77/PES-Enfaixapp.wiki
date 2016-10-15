# [COMPLETE ONLINE TUTORIAL HERE](https://www.linode.com/docs/databases/mysql/install-mysql-on-ubuntu-14-04)


# Before You Begin
## Ensure that you have followed the Getting Started and Securing Your Server guides, and the Linode’s hostname is set.

To check your hostname run:
> hostname 

> hostname -f

The first command should show your short hostname, and the second should show your fully qualified domain name (FQDN).

## Update your system:

> sudo apt-get update

> sudo apt-get upgrade

# Install MySQL

> sudo apt-get install mysql-server

During the installation process, you will be prompted to set a password for the MySQL root user as shown below. Choose a strong password and keep it in a safe place for future reference.

![Install MySql Image](https://www.linode.com/docs/assets/mysql-root-pw.png)

# Harden MySQL Server

Run the mysql_secure_installation script to address several security concerns in a default MySQL installation:

> sudo mysql_secure_installation

You will be given the choice to change the MySQL root password, remove anonymous user accounts, disable root logins outside of localhost, and remove test databases. It is recommended that you answer yes to these options. You can read more about the script in the [MySQL Reference Manual](https://dev.mysql.com/doc/refman/5.5/en/mysql-secure-installation.html).

# Use MySQL

## To log in to MySQL as the root user:

> mysql -u root -p

## When prompted, enter the root password you assigned when the mysql_secure_installation script was run.

You’ll then be presented with the MySQL monitor prompt:

>Welcome to the MySQL monitor.  Commands end with ; or \g.

>Your MySQL connection id is 1

>Server version: 5.0.45 Source distribution

>Type 'help;' or '\h' for help. Type '\c' to clear the buffer.

>mysql>


## To generate a list of commands for the MySQL prompt, enter \h. You’ll then see:
