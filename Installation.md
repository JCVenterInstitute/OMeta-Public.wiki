### Prerequisites

 - **Linux, Windows or MacOS**
 - **Java 1.8 or newer** - http://www.oracle.com/technetwork/java/javase/downloads/index.html
 - **MySQL 5.6 or newer** - https://www.mysql.com/downloads/
 - **OpenLDAP** - Required for user registration/management.
 - **Wildfly 10** - http://wildfly.org/downloads/
 - **Ant** - https://ant.apache.org/bindownload.cgi

### Build from Git

1. Fork this repository on Github.
2. Clone *your forked repository* (not our original one) to your system `git clone https://github.com/YOURUSERNAME/OMeta-Public.git`
3. `cd OMeta-Public/build`
4. Untar `target.tar` file which includes `modules',`standalone-ometa` and `scripts` folders.
5. Generate  the most recent `ometa.ear` file into `OMeta-Public/dist` and copy to `standalone-ometa/deployments/`

```shell
ant ear
cp OMeta-Public/dist/ometa.ear OMeta-Public/build/target/standalone-ometa/deployments
```

6. Copy `modules` and `standalone-ometa` folders to your **wildfly** directory.

### Create Database

1. Create database and database objects for OMETA and GUID application

```shell
$mysql> -h <Mysql-host> -u <user> -p
```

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