# Getting Started
## Prerequisites
* PostgreSQL 9.3+
* .NET 4.6+
* Npgsql 3.0+ with ER Designer compatibility

## Procedure
1. Install PostgreSQL 9.4 (Either docker or any other system are fine as long as the DB is reachable over the network.)
2. Intsall Npgsql with EF6 compatibility and Visual Studio designer support according to the instructions on their side.
3. Clone this project
5. Run the db creation script inside the Models/DBModel folder in any DB Management software you like on the default database postgres with the postgres user
6. Open Web.config and change the connection string named "projectbrokerEntities", so that the "host=" part equals to the IP address of the DB.
7. Run the Test Fill DB script.
8. Run the project and start coding