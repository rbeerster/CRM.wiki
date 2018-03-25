# Installation on CentOS 7

The prerequisites for installing the ChurchCRM application are:
* Apache web server
* PHP 7.x Hypertext Preprocessor
* MySQL or Mariah database

## Install Apache web server
```bash
    yum install httpd mod_ssl  
    systemctl enable httpd  
    systemctl start httpd
```

#### Fix  mod_rewrite prerequisite editing /etc/httpd/conf/httpd.conf
    51c151  
    < AllowOverride All  
    ---  
    > AllowOverride None  

#### Reload the web server
```bash
    systemctl reload httpd
```

#### Open the firewall
```bash
    firewall-cmd --permanent --zone=public --add-service=http
    firewall-cmd --permanent --zone=public --add-service=https
    firewall-cmd --reload
```

