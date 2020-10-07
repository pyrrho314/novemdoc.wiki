## Overview

The repo contains a docker-compose file that will start MongoDB and Mongo Express (web admin ui). This is the instructions on getting it started.


**NOTE**: Dependencies:
* Node 14.7+
* docker-compose (and therefore docker)

### Details

* [ ] pull novemdoc repo 
* [ ] git checkout **development** or appropriate branch.
  * this is the actual current branch, not quite ready to put back into development
* [ ] git checkout -b nameYouChooseBranch 
* [ ] start mongo
  * [ ] cd into 'mongoDocker' dir
  * [ ] create .env (see comment)
  * [ ] create local.novemdoc.cjs (see comment)
  * [ ] run launchMongo (command line, type './launchMongo'
    * it's set up to quit when you hit ctrl-c
* [ ] cd up and over to the 'scripts' subdirectory
* [ ] smoketest.js
  * [ ] look at source, it saves a couple of documents, then does a query.
  * [ ] run it, perhaps multiple times.
* [ ] go to the port you put in .env for ME_PORT, on localhost, e.g. 'localhost:7070"
  * It will ask for the username and password, use whatever you set in .env for ME_USERNAME (admin) and ME_PASSWORD
  * [ ] see the documents saved by smoketest.js in mongo
