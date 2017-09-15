Cross platform, minimal, JSON API built on ASP.NET Core 1.1 using EntityFrameworkCore 1.1 and PostgreSQL database. Included logic for initial seeding of database through articledata.json and articleinfodata.json files. In development, Environment Variables (ie webconfig) stored in appsettings.json

# Database 

* Tables: Will have 2 tables per entity, a meta table and entity table, linked together with a foreign key, which is the ID of entity table.

* ASP.NET Identity: Need 7 tables for identity which takes care of authorization and authentication (bearer tokens, user management, claims, roles)

* Try to intergrate Identity tables in Repository logic so that we don't have to maintain a seperate users table

# API

* Front end
