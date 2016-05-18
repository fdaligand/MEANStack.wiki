# Welcome to the MEANStack wiki!

## Installation procedure

### Ubuntu

* Install node.js from [the site](https://nodejs.org/en/) or simply ``` sudo apt-get install nodejs ```
* Install mongoDB following these steps :
    * Import the public key used by the package management system 
        * ``` sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10 ```
    * Create a list file for MongoDB
        * ``` secho "deb http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list ```
** Reload local package database
*** ``` sudo apt-get update ```
** Install MongoDB
*** ``` sudo apt-get install mongodb-org```
* Check the package.json file and run the installation of dependencies with ``` sudo npm install ```