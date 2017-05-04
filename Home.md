![Metalnx Logo](https://github.com/Metalnx/metalnx-web/blob/revision1/docs/IMAGES/mlx_logo_blue.png)

**Metalnx** is a Web application designed to work alongside the [iRODS (Integrated Rule-Oriented Data System)](http://irods.org/). It provides a graphical UI that can help simplify most administration, collection management, and metadata management tasks removing the need to memorize the long list of icommands.

The application allows administrators to monitor system health, manage users, storage resources, and content.  It allows users to manage content and metadata associated with content.

Key features of Metalnx include:

For **rodsadmin** users:

- **Dashboard:** Displays information on the system health.
- **User Management:** Add, edit and remove users from iRODS. 
- **Group Management:** Create, edit and remove iRODS groups.
- **User Profile Management:** Create user profiles that contain pre-defined groups and permission settings that can be applied to any iRODS users as needed.  
- **Resource Management:** Add, remove, and view information about storage resources in the iRODS grid.   

For **rodsuser** users:

- **Collection Management:** Add, edit, upload, download, copy, move, and delete objects / collections as needed.
- **Metadata Extraction:** Automatically extracts and  embedded metadata for .jpeg, .bam, .cram, & .vcf files into the ICAT.
- **Metadata Management:** Add, edit, & remove metadata tags in via the collection management page.
- **Metadata Templates:** Define templates with multiple metadata tags and default values.  Apply the template across one or many files from the Collection Management page. 
- **Sample Sheet Extraction:** Metalnx can extract metadata from an Illumina sample sheet if organized properly and included as one of the files in a bulk ingest of files.

Metalnx Components:

- Metalnx relies on Apache Tomcat to provide the necessary Java servlet environment to run the application.
- **Metalnx Web:** the application.  Metalnx is a Java based application.  The application is provided in an `rpm` package or `deb` package which requires that Apache Tomcat be installed first.  The application can be installed as a `war` file manually if so desired.
- **Remote Monitor Daemon (RMD)[https://github.com/Metalnx/metalnx-rmd/]:**  The Metalnx RMD is a small, lightweight daemon which is installed (via `rpm` or `deb` package) on each iCAT and resource server in the grid.  Metalnx RMD provides, on demand, basic availability information of each server in the iRODS grid which allows Metalnx to report on the overall health of the grid.  
- **Metalnx microservices[https://github.com/Metalnx/metalnx-msi/]:**  Metalnx provides a collection of iRODS microservices which will automatically extract and add to the ICAT embedded metadata in files uploaded to iRODS via Metalnx. **These microservices are not required in order for Metalnx to work, but if you want to use metadata extraction you must install the [Metalnx MSI package](https://github.com/Metalnx/metalnx-msi/wiki).**. The microservices are provided as `rpm` or `deb` packages.  They must be installed in the microservices directory on each iRODS server in the grid in order for the functionality to work.

Check out [Getting Started](https://github.com/Metalnx/metalnx-web/wiki/Getting-Started).

If you have any problems with Metalnx, check out [Troubleshooting](https://github.com/Metalnx/metalnx-web/wiki/Troubleshooting).

### License

Copyright © 2015-17 EMC Corporation.

This software is provided under the Software license provided in the [LICENSE](https://github.com/Metalnx/metalnx-web/blob/revision1/LICENSE.md) file.

