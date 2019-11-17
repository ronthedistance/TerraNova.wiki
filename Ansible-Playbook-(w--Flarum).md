This is a little messy so just bear with me through this small tutorial

#### Starting off, lets get a LAMP setup
So we need a LAMP in order to get the webserver up. I found a neat package called `tasksel` which is able to install a LAMP (minus PHP packages for you)
```yaml
- name: get package tasksel
    become: yes
    apt: pkg=tasksel state=latest
  - name: install LAMP using tasksel
    become: yes
    command: tasksel install lamp-server
```

After this we would now start choosing miscellaneous packages and the needed PHP packages
```yaml
- name: install all needed packages
    become: yes
    apt: pkg={{ item }} state=latest
    with_items:
    - fail2ban
    - curl
    - git
    - sed
    - vim
    - zip
    - php
    - php-cli
    - php-curl
    - php-dom
    - php-gd
    - php-json
    - php-mysql
    - php-mbstring
    - php-tokenizer
    - php-xml
    - php-zip
    - python-mysqldb
```

#### Installing Composer
So for Flarum, it requires composer to run. 

I use the following command to grab composer
```yaml
- name: download composer
    become: yes
    shell: curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer
```

#### Prepping and Installing Flarum
So naturally, since this is a webserver, you would want to place it into `/var/www/html`

However, since Apache automatically creates an `index.html` we need to remove it from the directory since flarum requires the directory to be empty. The code below automatically looks for the `index.html` file and removes it
```yaml
- name: remove files from install directory
    become: yes
    file:
      path: "/var/www/html/index.html"
      state: absent
```

After the file is removed, you can go ahead and install flarum into the `/var/www/html`

The following code is what I used.
```yaml
- name: create a flarum project on composer
    become: yes
    command: composer create-project flarum/flarum . --stability=beta
    args:
      chdir: /var/www/html
```

#### Allowing Apache permissions
Now Apache must need specific permissions in order for the right webpage to be displayed

For Flarum, the main index.php is located in the `/var/www/html/public` directory, and in order to display that, we must tell the "DocumentRoot" to point to that directory.  

Additionally, in order for Apache to do URL rewrites correctly, another chunk of code must be added.

The following code is for both HTTP and HTTPS 

```yaml
- name: modify apache2 config to point to flarum
    become: yes
    shell: sed -i "s%DocumentRoot /var/www/html%DocumentRoot /var/www/html/public%g" /etc/apache2/sites-available/000-default.conf
  - name: modify apache2 config to allow rewrite
    become: yes
    blockinfile:
      path: /etc/apache2/sites-available/000-default.conf
      insertafter: "DocumentRoot /var/www/html/public"
      block: |
        <Directory /var/www/html/public>
          AllowOverride All
        </Directory>
  - name: modify apache2 config to point to flarum
    become: yes
    shell: sed -i "s%DocumentRoot /var/www/html%DocumentRoot /var/www/html/public%g" /etc/apache2/sites-available/default-ssl.conf
  - name: modify apache2 config to allow rewrite
    become: yes
    blockinfile:
      path: /etc/apache2/sites-available/default-ssl.conf
      insertafter: "DocumentRoot /var/www/html/public"
      block: |
        <Directory /var/www/html/public>
          AllowOverride All
        </Directory>
```
***Note** that you could create your own configuration file to have your own specific settings, in this case we are going with defaults*

On top of that, Apache needs ownership and write permissions for all of the flarum files. To do this normally, we run `chmod` and `chown`. However since this is being run through ansible, there is a specific way to do it.

```yaml
- name: permissions for apache2 part 1
    become: yes
    file:
      path: "/var/www/html/"
      state: directory
      owner: www-data
      group: www-data
      mode: 0755
      recurse: true
  - name: permissions for apache2 part 2
    become: yes
    file:
      path: "/var/www/html/public/assets"
      state: directory
      owner: www-data
      group: www-data
      mode: 0755
      recurse: true
  - name: permissions for apache2 part 3
    become: yes
    file:
      path: "/var/www/html/storage"
      state: directory
      owner: www-data
      group: www-data
      mode: 0755
      recurse: true
```

#### Finalizing everything
So now since most of the configuration is done, we just need to make sure the services are up and runnning.

To enable TLS/SSL, use `a2enmod ssl` and `a2ensite defaul-ssl`
```yaml
- name: enable ssl through mod_ssl part 1 
    become: yes
    command: a2enmod ssl
  - name: enable ssl through mod_ssl part 2 
    become: yes
    command: a2ensite default-ssl
```
To enable mod_rewrite for Apache used `a2enmod rewrite`
```yaml
- name: enable mod rewrite
    become: yes
    command: a2enmod rewrite
```
For fail2ban to work, we use the enable ssh through the ufw service and turn on ufw
```yaml
- name: allow ssh through ufw
    become: yes
    command: ufw allow ssh
  - name: enable firewall
    become: yes
    service:
      name: ufw
      state: started
```
Finally to make sure all our changes go through, restart the apache2 service
```yaml
- name: start Apache
    become: yes
    service:
      name: apache2
      state: restarted
```

### MySQL 
Flarum needs a database for that to work correctly, so we must create a database and user for flarum on mysql. However, I was not able to do that, so we will do it the old-fashioned way, manually adding a database called flarum and a user called flarum.
```
sudo mysql -u root
    CREATE DATABASE flarum;
    CREATE USER 'flarum'@'localhost' IDENTIFIED BY 'password';
    GRANT ALL PRIVILEGES ON flarum.* To 'flarum'@'localhost';
    FLUSH PRIVILEGES;
    exit;
```