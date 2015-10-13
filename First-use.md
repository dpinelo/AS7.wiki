Now it is time to test application. For this test we will connect to SQLite local database created by AlephERP.

AlephERP is a desktop light weight client that needs business logic. This logic will create Forms (with UI files), will provide behaviour to them (with code on Javascript) and also an ORM (with xml definitions for database table). 

All this logic are on AlephERP-MainModules repository. So first of all, clone modules repository

> git clone https://github.com/dpinelo/AlephERP-MainModules.git

We will import data from this repository to AlephERP database (for this test, SQLite) later. 

Now run AlephERP, previously compiled (follow [Compiling](https://github.com/dpinelo/AlephERP/wiki/Compiling).

First, you will be asked to follow stylesheet for your application. It is only for look & feel.

After that, AlephERP data ask you to create your first server to connect. 
* Enter a name for your connection (I suggest, "Test")
* Choose "SQLite" from Connection Driver on Connection Configuration Form. 
* For database scheme use "public"
* Use "alepherp" for system table prefix.

Now, on login form, select Test server from "AlephERP Servers", and use User "admin". Leave empty password line edit.

When you click connect, AlephERP informs you that database does not have its structure properly created, and it is going to create.