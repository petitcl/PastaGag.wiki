## Dependencies: ##

The current only dependency of the project is **mongodb**. By default, you need to have a mongodb server running on **localhost:27017** (default port) and a database named **pastagag** created.

## Installation: ##

In order to install the pastagag project, you have to run these command lines:

**git clone https://github.com/freedonaab/PastaGag.git**

**cd Pastagag**

**npm install**

Then if you want to start it, just run:

**npm start**


In order to run the unit tests, open another terminal, go in the pastagag folder and then type:

**cd third-party/fake/fake/**

**npm start**

Then go in the pastagag folder and run:

**npm test**

## Configration ##

If you want to change some configuration settings like the database port/name, you have to look at the file **config/development.json**.