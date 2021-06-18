# MPOS: Quick Start Guide

### OS Setup

-   Ubuntu version:  `Ubuntu 18.04.5 LTS`

Update your server:

```
sudo apt-get update
sudo apt-get dist-upgrade
```
### Dependencies
- Apache version: `Apache/2.4.29 (Ubuntu)`

Install the folowing dependencies
```
sudo apt-get install git
sudo apt-get install build-essential libcurl4-openssl-dev libdb5.3-dev libdb5.3++-dev mysql-server
```
```
sudo apt-get install memcached php7.0-memcached php7.0-mysqlnd php7.0-curl php7.0-json php7.0-curl libapache2-mod-php7.0
sudo apt-get install php-mbstring php7.0-mbstring php7.0-xml
sudo apache2ctl -k stop; sleep 2; sudo apache2ctl -k start
```
**Note:** php5 can also be used instead of php7.0 if needed.

Open `localhost` in browser and check if apache home page is displayed.

### Download
Move into the default webroot of Ubuntu
```
cd /var/www
```
Fetch the latest version of  `MPOS`:
```
sudo git clone git://github.com/MPOS/php-mpos.git MPOS
```
```
cd MPOS
sudo git checkout master
php composer.phar install
```
