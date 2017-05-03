The Metalnx Web application depends on:

- Java 1.8 or higher
- iRODS 4.1.8+ or 4.2.0+
- MySQL 5.6 or higher
- PostgreSQL 9.3 or higher
- Tomcat 7 or higher

At a high level Metalnx is dependent on the following software components being available:

- The Metalnx application, the Metalnx Remote Monitor Daemon (RMD), and the Metalnx iRODS MSI (microservice) files all being built and available as either `.rpm` or `.deb` files.
- Apache Tomcat (for running EMC Metalnx which is a Java servlet)
- iRODS runtime API
- MySQL or PostgreSQL (we use a database to hold Metalnx operational information)
- Java 8