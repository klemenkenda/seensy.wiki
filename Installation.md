# Installation

Just clone the repository with ```git clone http://github.com/klemenkenda/seensy/```. Install all dependencies with ```npm install```. 

## Prerequisites
Seensy platform requires Node.js to be installed.

## Running a fresh instance
Just use ```npm start```.

## Closing
Send a SIGTERM signal to the instance to start graceful shutdown. You need to wait up to several minutes for all data to be saved.

## Running instance on previous state (data)
Use ```npm restart```.


# Testing
Run ```npm test``` to run unit tests.