## Web Application

The Metalnx Web application depends on:

- Java 1.8 or higher
- iRODS 4.1.8+ or 4.2.0+
- MySQL 5.6 or higher
- PostgreSQL 9.3 or higher
- Tomcat 7 or higher

There are two packages used by the Metalnx setup script: `pyscopg2` for PostgreSQL and `mysqldv` for MySQL. They are used to check whether or not the credentials entered are correct and Metalnx has access to the database. To install those packages, please run the following commands according to your OS distribuition:

### `RPM`
	# yum install python-psycopg2	     # PostgreSQL
	# yum install MySQL-python           # MySQL

### `DEB`
	# apt-get install python-psycopg2    # PostgreSQL
	# apt-get install python-mysqldb     # MySQL

## Docker Container

* [Docker 1.9.1](https://www.docker.com/)
* Metalnx source code (specifically the `packaging/docker` folder), (*This is needed if you are building the container locally*)
* Metalnx `war` file already built (refer to **Metalnx Build Guide**), (*This is needed if you are building the container locally*)
* Access to the Internet. The container building process needs to get files from the CentOS central repository in order to get the base system running.

