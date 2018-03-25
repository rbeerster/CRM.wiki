# Installation on CentOS 7

The prerequisites for installing the ChurchCRM application are:
* Apache web server
* PHP 7.x Hypertext Preprocessor
* MySQL or Mariah database

## Install Apache web server
    yum install httpd mod_ssl  
    systemctl enable httpd  
    systemctl start httpd

#### Fix  mod_rewrite prerequisite editing /etc/httpd/conf/httpd.conf
    51c151  
    < AllowOverride All  
    ---  
    > AllowOverride None  

#### Reload the web server
    systemctl reload httpd




