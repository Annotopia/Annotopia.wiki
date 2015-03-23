### Libraries

First steps:
 1. **Download Grails 2.2.1** (it is an older version of Grails and it can probably be updated, however, newer versions have not been tested)
 2. Set up **GRAILS_HOME**, I would also put **GRAILS_HOME/bin in your PATH**

### Applications

#### Apache Tomcat
The Annotopia application requires a servlet container to work. I would recommend installing Tomcat7. Tomcat6 has been also tested successfully.

#### MySQL database Installation 
Annotopia uses the MySQL relation detabase for managing users, people, systems, authentication tokens and more. 

On Mac Os X 10.9.2
* Follow these instructions http://www.macminivault.com/mysql-mavericks/

When I am developing I usually create a MySQL database with:
* CREATE DATABASE AnnotopiaDev DEFAULT CHARACTER SET utf8;

If you have [Docker](https://www.docker.com/), you can run a mysql instance like this:

    docker run -d --name mysql-annotopia -p 3306:3306 \
      -e MYSQL_ROOT_PASSWORD=passwordhere -e MYSQL_DATABASE=AnnotopiaDev mysql

#### Virtuoso Open Source 6.1.8 Installation 
Virtuoso is the Triple Store that Annotopia uses to store annotation.

On Mac Os X 10.6.8
* Downloaded the code from [this location](http://sourceforge.net/projects/virtuoso/files/virtuoso/6.1.8/virtuoso-opensource-6.1.8.tar.gz/download)
* Followed [these instructions](http://virtuoso.openlinksw.com/dataspace/doc/dav/wiki/Main/VOSMake) (Build Recipe and Installation)
* Default location /usr/local/virtuoso-opensource/bin
* To startup: sudo virtuoso-t -f -c /usr/local/virtuoso-opensource/var/lib/virtuoso/db/virtuoso.ini
* Open http://localhost:8890/ for the 'conductor' dba/dba

If you have [Docker](https://www.docker.com/), you can run a Virtuoso instance like this:

    docker run -d --name virtuoso-annotopia -p 8890:8890 -p 1111:1111 stain/virtuoso
