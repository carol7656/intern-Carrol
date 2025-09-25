# Task

## 1. Run a local WordPress site on your computer
### 1) Set environment variables
```
zhouwanting@CaroldeMacBook-Pro ~ % mkdir -p ~/wp-docker && cd ~/wp-docker
cat > .env << 'EOF'
MYSQL_ROOT_PASSWORD=change_root_pwd
MYSQL_DATABASE=wordpress
MYSQL_USER=wpuser
MYSQL_PASSWORD=change_user_pwd
WORDPRESS_TABLE_PREFIX=wp_
WORDPRESS_DEBUG=0
HOST_HTTP_PORT=8080
EOF
```
### 2) Based on .yaml, use docker compose to start a container
```
zhouwanting@CaroldeMacBook-Pro wp-docker % docker-compose up -d      
[+] Running 34/34
 ✔ wordpress Pulled                                                       20.5s 
 ✔ db Pulled                                                              12.3s 
                                                                             
[+] Running 5/5
 ✔ Network wp-docker_default  Created                                      0.0s 
 ✔ Volume wp-docker_wp_data   Created                                      0.0s 
 ✔ Volume wp-docker_db_data   Created                                      0.0s 
 ✔ Container wp-db            Healthy                                     11.3s 
 ✔ Container wp-app           Started                                     10.8s 
```

### 3) Get contents from .yaml
```    
zhouwanting@CaroldeMacBook-Pro wp-docker % cat ./docker-compose.yml 
services:
  db:
    image: mariadb:11
    container_name: wp-db
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - db_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 10s
      timeout: 5s
      retries: 5

  wordpress:
    image: wordpress:php8.3-apache
    container_name: wp-app
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
    ports:
      - "${HOST_HTTP_PORT}:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_NAME: ${MYSQL_DATABASE}
      WORDPRESS_DB_USER: ${MYSQL_USER}
      WORDPRESS_DB_PASSWORD: ${MYSQL_PASSWORD}
      WORDPRESS_TABLE_PREFIX: ${WORDPRESS_TABLE_PREFIX}
      WORDPRESS_DEBUG: ${WORDPRESS_DEBUG}
    volumes:
      - wp_data:/var/www/html

volumes:
  db_data:
  wp_data:                                   

```
!(/Users/zhouwanting/Downloads/Petpaw/wpinstall.jpg "install")

!(/Users/zhouwanting/Downloads/Petpaw/install done.png)
## 2. Install and activate the All-in-One WP Migration plugin
!(/Users/zhouwanting/Downloads/Petpaw/plugins.png)

## 3. Import this backup: lifepaws-demo.wpress
### 1) Reset upload file size limitation
```
zhouwanting@CaroldeMacBook-Pro wp-docker % docker exec -it wp-app bash
root@32e3ecd48d9a:/var/www/html# echo -e "upload_max_filesize=512M\npost_max_size=512M\nmemory_limit=512M\nmax_execution_time=300" > /usr/local/etc/php/conf.d/uploads.ini
root@32e3ecd48d9a:/var/www/html# exit
exit
zhouwanting@CaroldeMacBook-Pro wp-docker % docker-compose stop      
[+] Stopping 2/2
 ✔ Container wp-app  Stopped                                           1.2s 
 ✔ Container wp-db   Stopped                                           0.4s 
zhouwanting@CaroldeMacBook-Pro wp-docker % docker-compose up -d   
[+] Running 2/2
 ✔ Container wp-db   Healthy                                          10.6s 
 ✔ Container wp-app  Started                                           0.2s 
```
### 2) Import backup
!(/Users/zhouwanting/Downloads/Petpaw/update size.png)

## 4. Find the user intern_test and reset the password so you can log in
### 1) Get into container console
```
zhouwanting@CaroldeMacBook-Pro wp-docker % docker exec -it wp-app bash
```
### 2) Download WP-CLI and chmod execution permission
```
root@32e3ecd48d9a:/var/www/html# curl -O https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar
php wp-cli.phar --info               
chmod +x wp-cli.phar
mv wp-cli.phar /usr/local/bin/wp
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 6975k  100 6975k    0     0  17.5M      0 --:--:-- --:--:-- --:--:-- 17.5M
OS:	Linux 6.8.0-64-generic #67-Ubuntu SMP PREEMPT_DYNAMIC Sun Jun 15 20:23:40 UTC 2025 aarch64
Shell:	
PHP binary:	/usr/local/bin/php
PHP version:	8.3.25
php.ini used:	
MySQL binary:	
MySQL version:	
SQL modes:	
WP-CLI root dir:	phar://wp-cli.phar/vendor/wp-cli/wp-cli
WP-CLI vendor dir:	phar://wp-cli.phar/vendor
WP_CLI phar path:	phar:///var/www/html/wp-cli.phar
WP-CLI packages dir:	
WP-CLI cache dir:	/root/.wp-cli/cache
WP-CLI global config:	
WP-CLI project config:	
WP-CLI version:	2.12.0
```
### 3) Use WP-CLI to change password
```
root@32e3ecd48d9a:/var/www/html# wp user update intern_test --user_pass="lifepaws1234" --allow-root
Success: Updated user 2.
```
### 4) Use new password to login
!(/Users/zhouwanting/Downloads/Petpaw/reset password.png)

# Bonus
## Suggest one or two improvements to make WordPress more secure
1) Use a reverse proxy to deploy a HTTPS certificate to encrypt data;
2) Build a host machine into an isolated environment, which can only be accessed by using a pair of asymmetric encryption algorithms, like an OpenSSH by applying elliptic curves.

