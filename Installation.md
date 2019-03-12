### Prerequisites

 - **Linux, Windows or MacOS**
 - **Java 1.8 or newer** - http://www.oracle.com/technetwork/java/javase/downloads/index.html
 - **MySQL 5.6 or newer** - https://www.mysql.com/downloads/
 - **OpenLDAP** - Required for user registration/management.
 - **Wildfly 15** - http://wildfly.org/downloads/
 - **Maven** - http://maven.apache.org/download.cgi

### Build from Git

1. Fork this repository on Github.
2. Clone *your forked repository* (not our original one) to your system.
3. Install Common-Utils and ontocat jars into maven repository. 
4. Build OMeta project
5. Untar `<OMeta-Public>/web/src/site/docs/target.tar` file which includes `modules`, `ometa-redirect-content`, `standalone-ometa` and `scripts` folders.
6. Copy the most recent `ometa.ear` file into standalone folder.  

```shell
git clone https://github.com/YOURUSERNAME/OMeta-Public.git
cd OMeta-Public
mvn install:install-file -Dfile="<OMeta-Public>/lib/Common-Utils-1.0.jar" -DgroupId=org.jcvi -DartifactId=Common-Utils -Dversion=1.0 -Dpackaging=jar
mvn install:install-file -Dfile="<OMeta-Public>/lib/ontocat-0.9.9.1.jar" -DgroupId=uk.ac.ebi.microarray -DartifactId=ontocat -Dversion=0.9.9.1 -Dpackaging=jar
mvn package -DskipTests
cd web/src/site/docs
mkdir target
tar -C target -xvf target.tar
cd target
cp <OMeta-Public>/ear/target/ometa.ear ./standalone-ometa/deployments/
```

### Create Database

1. Create database and database objects for OMETA and GUID application

```shell
$mysql> -h <Mysql-host> -u <user> -p
```

> Update **testuser** with your admin username on **OMETA_IFX_PROJECTS_db.sql** to be able to access OMeta on startup.  

2. Run script `OMETA_IFX_PROJECTS_db.sql` to set database and users. Script will create `ifx_projects` database, and `ifx_projects_app` and `ifx_projects_adm` users. Default password is `welcome`,and it should be changed before production use.
> You can run OMETA_IFX_PROJECTS_db_Cleanup.sql script to clean up database ifx_projects and its users.

```shell
$mysql> source db/OMETA_IFX_PROJECTS_db.sql
```

3. Run script `OMETA_GUID_db.sql`. Script will create database `jcvi_guid`, and users `jcvi_guid` and `jcvi_admin`. Default password is `welcome`,and it should be changed before production use.
> You can run OMETA_GUID_db_Cleanup.sql script to cleanup database jcvi_guid and its users.

```shell
$mysql> source db/OMETA_GUID_db.sql
```

### Configure Wildfly

1. Update `<target>/standalone-ometa/configuration/standalone.xml` file with your mysql configuration. 
* Replace GUID mysql server information `[GUID_SERVER_URL]` with your GUID connection url and security credentials `[GUID_SERVER_USERNAME]` with username and `[GUID_SERVER_PASSWORD]` with password.
* Replace OMeta mysql server information `[OMETA_SERVER_URL]` with your OMETA connection url and security credentials `[OMETA_SERVER_USERNAME]` with username and `[OMETA_SERVER_PASSWORD]` with password.
* Replace your LDAP configuration `[LDAP_URL]` with your LDAP host, and change `[COMPANY_DOMAIN]` with your company domain. Dont forget to edit related module options if your LDAP configuration is different.
> If you want to replace the security name (jcvi), you need to update related fields under security realm in `standalone.xml` and in `jboss-web.xml`
* Replace default host `[DEFAULT_HOST]` field with your host.
2. Copy `<target>/modules`, `<target>/ometa-redirect-content` and `<target>/standalone-ometa` folders into your `wildfly` instance.

```shell
cp -R <target>/modules <target>/ometa-redirect-content <target>/standalone-ometa <wildfly>/
```

Start
```shell
<wildfly>/bin/standalone.sh -Djboss.server.base.dir=<wildfly>/standalone-ometa
```

Stop
```shell
<wildfly>/bin/jboss-cli.sh -Djboss.server.base.dir=<wildfly>/standalone-ometa --connect controller=<HOST>:9990 command=:shutdown
```

Debug 
```shell
<wildfly>/bin/standalone.sh -Djboss.server.base.dir=<wildfly>/standalone-ometa --debug 8787
```
> Replace ```<wildfly>``` with your wildfly path. 


You can now access to Ometa at ```http://<hostname>:8080/ometa```
