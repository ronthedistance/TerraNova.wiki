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
