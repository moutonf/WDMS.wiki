# **Web Defacement Monitoring Tool**

Periodically monitor the content of your webpage and check for the presence or absence of certain contents in it. Analyse if your website contents changes and get notified accordingly. The intent of defacement is usually to change, vandalize, delete content or intercept information. Defacement monitoring can prevent far reaching consequences and “pharming” of potential customers.

## _**Structure of The WDMS Tool**_

The WDMS makes use of the Windows and Linux environment.

## _**Getting Started**_

## _**Download Source Code**_
[WDMS Source Code](https://github.com/moutonf/WDMS.git)

## Windows Environment
**Download VSphere for Windows** 

[VMware ESXi](https://146.64.213.226/)

## Virtual Environment
The Virtual Environment has 3 virtual machines on it (2 Windows machines and 1 Linux machine).
Use the following _credentials_  are used for accessing the _Virtual Environment_.

_IP address/Name:_ **146.64.213.226**

_User name:_ **student**

_Password:_ **SkY9gfhn**

Use the following _credentials_  are used for accessing the Linux machine on the _Virtual Environment_.

_User name:_ **tebogo**

_Password:_ **1234**

**Download XAMMP**

[Windows XAMMP](https://www.apachefriends.org/download.html)

## Linux Environment
**Install LAMP on Ubuntu**

[_Ubuntu 14.04_](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-14-04)

[_Ubuntu 16.04_](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu)

## _**Basic Usage**_
## Linux Environment
The following commands are to be executed in a Linux terminal.

**Ubuntu v14.04** uses the **wdmsScripts3.php**

**Ubuntu v16.04** uses the **wdmsScripts2.php**

* _Initialise everything and add to database_ 

`$php wdmsScript.php -e <Email Address> -w <Webserver Domain> -s <Server Address> -p <Path To Web Docs> -i`

* _Verify website content_ 

`$php wdmsScript.php -e <Email Address> -w <Webserver Domain> -s <Server Address> -p <Path To Web Docs> -v`

* _Delete all content from database_ 

`$php wdmsScript.php -e <Email Address> -w <Webserver Domain> -s <Server Address> -p <Path To Web Docs> -d`

* _Force updating of all content_ 

`$php wdmsScript.php -e <Email Address> -w <Webserver Domain> -s <Server Address> -p <Path To Web Docs> -f`

* Help 

`$php wdmsScript.php -h`