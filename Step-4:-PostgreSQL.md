Install PostgreSQL Press Next Will force you to enter a password. and press Install until complete.

Open pgAdmin 4 Enter the password you installed. press OK

Open the Bayshore folder. then copy .env.example to .env open with Notepad

Open pgAdmin 4 go to Servers > Right Click PostgreSQL > Properties > Connection

Example:
POSTGRES_URL=postgresql://user:password@your-host:5432/database

ALLNET_PORT=80

user to postgres

password to Enter the password you installed

your-host to localhost

database to DataBase Name WMMT

ALLNET_PORT= 20080 to 80

Then Save

