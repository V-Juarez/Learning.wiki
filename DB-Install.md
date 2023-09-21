# Install DB

## Mysql

```sh
sudo pacman -S mysql
# or mariadb
```

```sh
sudo mysql_install_db --user=mysql --basedir=/usr --datadir=/var/lib/mysql
```

```sh
sudo systemctl start mariadb
```

```sh
sudo systemctl enable mariadb
```

```sh
sudo systemctl status mariadb

● mariadb.service - MariaDB 11.1.2 database server
     Loaded: loaded (/usr/lib/systemd/system/mariadb.service; enabled; preset: d>
     Active: active (running) since Wed 2023-09-20 22:59:13 CST; 22s ago
       Docs: man:mariadbd(8)
```

[Install Mysql | Arch linux](https://www.geeksforgeeks.org/how-to-install-and-configure-mysql-on-arch-based-linux-distributionsmanjaro/)

## Postgresql

```sh
sudo pacman -S postgresql
```

```sh
sudo su - postgres
```

```sh
initdb --locale en_US.UTF-8 -D /var/lib/postgres/data
```

```sh
sudo systemctl start postgres
```

```sh 
sudo systemctl enable postgres
```

```sh
sudo systemctl status postgres
```

[Instalar postgres | arch](https://linuxhint.com/install-postgresql-10-arch-linux/)


## MongoDB

```sh
yay -S mongodb-bin
```

```sh
sudo systemctl start mongodb.service
```

```sh
sudo systemctl enable mongodb.service
```

[Install MongoDB](https://www.geeksforgeeks.org/how-to-install-mongodb-on-arch-based-linux-distributionsmanjaro/)