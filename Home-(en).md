## About the central server
Aha Central Server is the central server of the Aha Storage System, which is an API for uploading files to storage servers. In addition to the API function, it also splits files into chunks for their subsequent transfer to storage servers.
A graphical interface in the form of a web application is also available for downloading files.

## System dependencies
The following servers are required for the operation of the central server and the entire storage system:
1. PostgreSQL database server with [A.S.S. database](https://github.com/Sawtooth04/AhaCentralServerDB );
1. At least one available [storage server](https://github.com/Sawtooth04/AhaStorageServer );
1. The server to deploy (for example, Tomcat).

## Configuration
The configuration of the central server is performed by editing the application.properties file.
The following options are available:
- server.port - the port that will be listened to by the central server;
- logging.level.org.springframework.web.* - Spring logging level;
- logging.level.org.springframework.security - logging level of the authorization and authentication system;
- spring.datasource.url - connection string to the A.S.S. database (for example, jdbc:postgresql://localhost:5432/aha);
- spring.datasource.username - login of the database user;
- spring.datasource.password - the password of the database user;
- spring.servlet.multipart.max-file-size - the maximum size of the downloaded file (for example, 8192MB);
- spring.servlet.multipart.max-request-size - the maximum size of the incoming request (recommended value >= max-file-size);
- cors.allowed-origins - addresses from which requests will be processed (if a web application is used, its address must be specified here);
- file.chunk.size - the size of chunks in bytes into which files will be split;
- customer.name.min-length - the minimum length of the user name;
- customer.name.max-length - the maximum length of the user name;
- customer.password.min-length - the minimum length of the user's password;
- customer.password.max-length - the maximum length of the user's password;
- sys.temp.folder - folder for temporary files (used when building a file from chunks);
- sys.pool.max-threads-count - the maximum number of threads in the pool (used, for example, when splitting chunks).
> [!IMPORTANT]
> There are other parameters in the configuration file, but changing them may cause the system to malfunction. Changing them is not recommended.

An example of a ready-made configuration file can be found directly in the project.

## Authorization
Some features of the system are not available to ordinary users. To gain access to them, the system administrator must grant the **admin role**
for the corresponding user (see CustomerRole and Role tables of [A.S.S. database](https://github.com/Sawtooth04/AhaCentralServerDB)).

## Storage Server Roles
Storage servers can perform two roles:
1. Standard storage server;
1. Backup storage server.

The standard storage server receives separate chunks of the file, thus saving storage space.
The backup of the storage server is received by **all** chunks sent by the central server.
Thus, the system can be configured both for greater data security and for optimal storage.
The mood can be thrown out using the web interface or by editing the [A.S.S. database](https://github.com/Sawtooth04/AhaCentralServerDB ))
((see "Storage Server" and "Storage Server Status" tables).

## Web application
You can also use a web application to interact with the system.
When deploying it, it is important to specify the central server in the "proxy" parameter of the **package file.json**.