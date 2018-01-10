# Installing the SensorThingsServer on a Linux machine
The installation is done in three steps. First you need to install PostgreSQL with PostGIS, then you need to install Tomcat, finally you deploy the SensorThingsServer in Tomcat.

## Install PostgreSQL with PostGIS

First you need to install PostgreSQL with PostGIS. On Debian derivatives these can be installed with a single command (version numbers might change):
```
apt-get install postgresql postgis postgresql-9.5-postgis-scripts pgadmin3
```
Next you need to set up a password for the `postgres` admin account, and set up a user and database for the SensorThingsServer to use.

1. First set a password for the `postgres` user.

    1. Run the psql command from the postgres user account: `sudo -u postgres psql postgres`
    1. Set the password: `\password postgres`
    1. Enter a password.
    1. Close psql.

1. Open pgadmin3 (postgres admin userinterface) and connect using user postgres
1. Create a user for the SensorThingsServer (user `sensorthings`)

    1. Right-click Login Roles -> New Login Role
    1. Enter a name (`sensorthings`)
    1. Enter a password (twice)
    1. Click OK

1. Create a new database (database sensorthings)

    1. Right-click Databases -> new Database
    1. Give a name (`sensorthings`)
    1. Set owner to "`sensorthings`" (if that's what you called the user in step 3.2)
    1. Do not set a Template
    1. Click ok

1. Navigate to database sensorthings as user postgres
1. Initialise PostGIS on the newly created database
    1. With the database sensorthings selected, click the SQL button in the menu bar
    1. Enter the query `CREATE EXTENSION postgis;`
    1. Click the green "run" button

1. (Optional) If you want to use UUIDs as ID, initialise the uuid-ossp extension
    1. Enter the query `CREATE EXTENSION uuid-ossp;`
    1. Click the green "run" button

You now have PostgreSQL installed, with an empty database ready for use by the SensorThingsServer.

## Install tomcat

You can either download Tomcat from the [tomcat website](https://tomcat.apache.org/download-80.cgi), or use the version of you distribution.

## Deploy the SensorThingsServer in Tomcat

Copy the `SensorThingsServer-x.x.war` to the tomcat `webapps` folder. It's best to rename the war to just `SensorThingsServer.war` to make upgrading easier when a new version is release.
If you deploy the SensorThingsServer for the first time, a configuration file is copied to `conf/Catalina/localhost/SensorThingsServer.xml`. You need to edit this file, and set up the database connection details.
```
<Resource
    name="jdbc/sensorThings" auth="Container"
    type="javax.sql.DataSource" driverClassName="org.postgresql.Driver"
    url="jdbc:postgresql://localhost:5432/sensorthings"
    username="sensorthings" password="ChangeMe"
    maxTotal="20" maxIdle="10" maxWaitMillis="-1"
    defaultAutoCommit="false"
/>
```
You need to change some things:
* the url from `jdbc:postgresql://database:5432/sensorthings` to `jdbc:postgresql://localhost:5432/sensorthings`
* the username to what you set up in step 3.2 above
* the password to what you set up in step 3.3 above
* If you want to use String or UUID ids, change the persistence.persistenceManagerImplementationClass

After saving the file, Tomcat will automatically reload the service.

To initialise the database, go to `http://localhost:8080/SensorThingsService/DatabaseStatus`. This should list a large number of SQL commands that the server wishes to execute in order to initialise the database. Click the `Do Update` button to update the database.

# Done
You should now have a SensorThings API service running at: `http://localhost:8080/SensorThingsService/v1.0`. Have a look at the other options in `conf/Catalina/localhost/SensorThingsServer.xml` to see what can be configured.

