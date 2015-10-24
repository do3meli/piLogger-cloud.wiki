# Server Installation Manual
This document describes how servers for running the piLogger-Cloud should be installed.

## All Servers

1. Set a new hostname and add the name to the localhost line in `/etc/hosts`
   ```
   sudo vi /etc/hostname
   sudo vi /etc/hosts
   ```
    
2. Fully bring the system up to date
   ```
   sudo apt-get update
   sudo apt-get dist-upgrade
   sudo reboot
   ```

3. Set the timezone correctly
   ```
   sudo timedatectl set-timezone Europe/Zurich
   ```

## MySQL Server

1. Install MySQL Server
   ```
   sudo apt-get install mysql-server
   ```

2. Change bind-address to 0.0.0.0 in the mysql config file
   ```
   sudo vi /etc/mysql/my.cnf 
   ```

3. create a new empty database
   ```
   CERATE DATABASE piCloudDB;
   ```  

4. Create a database users for each web server
   ```
   CREATE USER 'piweb1'@'172.31.18.178' IDENTIFIED BY 'l6zCpm7Ad6fcY3OP3Wg2';
   ```

5. Grant permission to each web user on the database
   ```
   GRANT ALL PRIVILEGES ON piCloudDB.* TO 'piweb1'@'172.31.18.178';
   ```

6. fill the database with some data
   ```
   mysqldump -u root -p piCloudDB > backup.sql
   ```
   or create some empty tables as described in [[MySQL Database Schema]]

## Web Server

1. Install PHP5, MySQL Client, Apache2 and Git
   ```
   sudo apt-get install php5 php5-mysql git
   ```

2. Install composer
   ```
   curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer
   ```

3. Enable Apache's mod_rewrite and mod_headers
   ```
   sudo a2enmod rewrite
   sudo a2enmod headers
   sudo service apache2 restart
   ```

4. Install repositories
   ```
   cd
   git clone https://github.com/do3meli/piLogger-cloud-frontend.git
   cd piLogger-cloud-frontend
   composer install
   
   cd
   git clone https://github.com/do3meli/piLogger-cloud-rest.git
   cd piLogger-cloud-rest
   composer install
   ```

5. Disable the default Apache site
   ```
   sudo a2dissite 000-default.conf
   ```

6. Create a virtual server config file
   ```
   sudo vi /etc/apache2/sites-available/piLogger-cloud-frontend.conf
   sudo vi /etc/apache2/sites-available/piLogger-cloud-rest.conf
   ```

7. Create links in `/var/www/`
   ```
   sudo rm -rf /var/www/html
   cd /var/www
   sudo ln -s /home/ubuntu/piLogger-cloud-rest/src/ piLogger-cloud-rest
   sudo ln -s /home/ubuntu/piLogger-cloud-frontend/src/ piLogger-cloud-frontend
   ```

8. Enable the newly created sites in Apache
   ```
   sudo a2ensite piLogger-cloud-rest
   sudo a2ensite piLogger-cloud-frontend
   sudo service apache2 restart
   ```

9. Configure MySQL Settings in both config.ini files
   ```
   cd /home/ubuntu/piLogger-cloud-frontend/
   cp sample.config.ini config.ini
   cd /home/ubuntu/piLogger-cloud-rest/
   cp sample.config.ini config.ini
   ```
   
10. Install and build the Cassandra C++ Driver
   ```
   sudo apt-get install git g++ make cmake libuv-dev libssl-dev php5 php5-dev libgmp-dev libpcre3-dev
   cd /home/ubuntu/piLogger-cloud-rest/vendor/datastax/php-driver/
   git submodule update --init
   cd ext
   sudo ./install.sh
   ```

11. add the following line to `/etc/php5/cli/php.ini` and `/etc/php5/apache2/php.ini`
   ```
   extension=/usr/lib/php5/20121212/cassandra.so
   ```

12. Finally reboot the server
   ```
   sudo reboot
   ```

## Cassandra Server

1. Install OpenJDK and libjna
   ```
   sudo apt-get install openjdk-7-jre libjna-java
   ```

2. Add the DataStax Repository to the package manager
   ```
   echo "deb http://debian.datastax.com/community stable main" | sudo tee -a /etc/apt/sources.list.d/cassandra.sources.list
   ```

3. Install the repository key
   ```
   curl -L http://debian.datastax.com/debian/repo_key | sudo apt-key add -
   ```
4. Install Cassandra
   ```
   sudo apt-get update
   sudo apt-get install dsc21=2.1.10-1 cassandra=2.1.10
   ```

5. Stop the Service and remove the default data
   ```
   sudo service cassandra stop
   sudo rm -rf /var/lib/cassandra/data/system/* 
   ```

6. Adjust the Cassandra configuration as needed and start up the service again
   ```
   sudo vi /etc/cassandra/cassandra.yaml
   ```