# Before Installation
Make sure your system has all dependencies necessary for the Metalnx Web application to work. For more information about it, check out the [Dependencies](https://github.com/Metalnx/metalnx-web/wiki/Dependencies) section on our Wiki.

# Download Binary Packages
**You do not need to build Metalnx from scratch** unless you want to. We already provide all packages needed to run Metalnx in your environment. The packages are available on our [Bintray repository](https://bintray.com/metalnx):

- [RPM](https://bintray.com/metalnx/rpm/download_file?file_path=emc-metalnx-webapp-1.1.1-3.noarch.rpm)
- [DEB](https://bintray.com/metalnx/deb/download_file?file_path=pool%2Fe%2Femc-metalnx-web%2Femc-metalnx-webapp-1.1.1-3.deb)

In case you want older versions of the microservices, all binary packages are hosted at the [Metalnx page](https://bintray.com/metalnx) on Bintray. Click on the links to find older versions of [RPM](https://bintray.com/metalnx/rpm/emc-metalnx-web) and [DEB](https://bintray.com/metalnx/deb/emc-metalnx-web) packages.

# Releases
If you want to know what is new in each relase, check out all releases of this project [here](https://github.com/Metalnx/metalnx-web/releases).

# Installing Metalnx

**1)** Verify that the Tomcat web server is running using the systemctl command

    systemctl status tomcat

**2)** As root, install the Metalnx application from either the rpm or deb package built.  The packages will have names similar to:

`emc-metalnx-webapp-1.1.1-X.noarch.rpm`	(CentOS / RHEL like systems)
`emc-metalnx-webapp-1.1.1-X.noarch.deb`	(Debian like systems)

On CentOS install the Metalnx application package, as root, using the command:

    # rpm –ivh emc-metalnx-webapp-1.0-1.noarch.rpm

On a Debian-like system install the Metalnx application, as root, using the command:

    # dpkg –i emc-metalnx-webapp-1.0-1.noarch.deb

## Configure the Metalnx Database 


**NOTE: The Metalnx Database MUST be setup prior to starting Metalnx (the Setup Metalnx step).**

The command to setup the database will vary between whether you will use MySQL or PostgreSQL as the Metalnx database. The steps are logically similar.

**Configure using PostgreSQL**

**1)** Become the user postgres using the command:

    # su – postgres

**2)** Start the utility psql using the command:

    # psql

**3)** Create the database user metalnx for communication with the database.  (You can use a different database user name and password, but doing so will require manual edits to the Metalnx configuration files.) 

    Postgres=# CREATE USER metalnx WITH PASSWORD 'metalnx';

**NOTE:** You can use any database password that you can remember.  The username, `metalnx`, however is fixed.

**4)** Create the database metalnx for metalnx to use.   (The choice of database name `metalnx` is fixed.)

    Postgres=# CREATE DATABASE "metalnx";

**5)** Grant the user metalnx accress rights on the Metalnx database

    Postgres=# GRANT ALL PRIVILEGES ON DATABASE "metalnx" TO metalnx;

**6)** Exit the psql utility with the command:

    Postgres=# \q

Some extra configuration may be needed for Metalnx to be able to authenticate correctly against Postgres.

Open the Postgres HBA configuration file:

	# vim /var/lib/pgsql/data/pg_hba.conf
	
Find the lines that look like this, near the bottom of the file:

	host    all             all             127.0.0.1/32            ident
	host    all             all             ::1/128                 ident

Replace *ident* with *md5* or *trust*:

	host    all             all             127.0.0.1/32            md5
	host    all             all             ::1/128                 md5

Then, start and enable Postgres:

	# systemctl start postgresql
	# systemctl enable postgresql

**Configure using MySQL**

**1)** Become the user mysql root user using the command:

    # mysql – u root -p

**NOTE:** You will have to provide the MySQL root database password established when MySQL was first setup.

**2)** Create the database user metalnx for communication with the database.  (The choice of database name `metalnx` is fixed.) 

    mysql> CREATE USER ‘metalnx’@’<HOSTNAME>’ IDENTIFIED BY ‘metalnx’;

**3** Create the database metalnx for metalnx to use.   (You can choose to use a different username name, but doing so will require manual edits to the Metalnx configuration files.)

    mysql> CREATE DATABASE metalnx;

**4)** Grant the user metalnx accress rights on the Metalnx database

    mysql> GRANT ALL PRIVILEGES ON * . * TO ‘metalnx’@’<HOSTNAME>’;

**5)** Now reload the privileges so they take effect:

    mysql> FLUSH PRIVILIGES:

**6)** Exit the mysql utility with the command:

    mysql> quit;
