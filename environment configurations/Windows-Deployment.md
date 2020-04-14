# Deployment Notes

## Postgres / Appfactory Initialization
* open CMD box (terminal) Run as administrator
* CD into migrations folder and pull master branch
``` javascript
cd \workspace\appfactory-migrations
git pull origin master
```
* open 2nd CMD box (terminal) Run as administrator and start psql
* drop and create appfactory database
* create schemas and set owner to appowner
* check schemas
* quit psql
``` javascript
psql
gmarshall=# drop database appfactory;
DROP DATABASE
gmarshall=# create database appfactory;
CREATE DATABASE
gmarshall=# \c appfactory
You are now connected to database "appfactory" as user "gmarshall".
appfactory=# create schema app;
CREATE SCHEMA
appfactory=# alter schema app owner to appowner;
ALTER SCHEMA
appfactory=# create schema metadata;
CREATE SCHEMA
appfactory=# alter schema metadata owner to appowner;
ALTER SCHEMA
appfactory=# \dn
   List of schemas
   Name   |  Owner
----------+----------
 app      | appowner
 metadata | appowner
 public   | postgres
(3 rows)
appfactory=# \q
```
* return to 1st CMD box
* load data from migrations\V1.1__initial_setup.sql
``` javascript
psql appfactory < migrations\V1.1__initial_setup.sql
```
## Services Application
* open CMD box (terminal) Run as administrator
* CD into servcies folder and pull master branch
* pull services repo
* set NODE_ENV to production
* build services application updating ./dist folder structure
* start services application
``` javascript
cd \workspace\services
git pull origin master
set NODE_ENV=production
npm run build
node dist\index.js
```

## Vue Application
* open CMD box (terminal) Run as administrator
* CD into servcies folder and pull master branch
* pull services repo
* update node_modules folder tree; it may be necessary to delete node_modules & reinstall if build step hangs
``` javascript
cd \workspace\appfactory
git pull origin master
npm install
```
* stop Web site in Internet Information SErvices (IIS) Manager
* set NODE_ENV to development
* build appfactory application updating ./dist folder structure
* restart Web site in Internet Information SErvices (IIS) Manager
``` javascript
set NODE_ENV=development
npm run build
```









