# mongo-unit

[![npm version](https://img.shields.io/npm/v/mongo-unit)](https://www.npmjs.com/package/mongo-unit)
[![npm downloads](https://img.shields.io/npm/dm/mongo-unit)](https://www.npmjs.com/package/mongo-unit)
[![CI](https://github.com/mikhail-angelov/mongo-unit/actions/workflows/ci.yml/badge.svg)](https://github.com/mikhail-angelov/mongo-unit/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/npm/l/mongo-unit)](LICENSE)

This library simplifies integration tests for Node.js applications that use MongoDB.
It starts a local MongoDB process with the [mongodb-memory-server](https://github.com/nodkz/mongodb-memory-server) library
and runs it in in-memory mode, which keeps your tests fast.

### How to use it

Since running embedded mongo takes some time, we need to config `mocha` to wait until mongo is up and running, the easiest way to do it add `--delay` flag for `mocha` and handle async flow, like this

```
//package.json
...
"scripts": {
        ...
        "test": "mocha ./**/*.spec.js --delay",
        ...
    },
...
```

add init.spec.js

```javascript
//init.spec.js
const mongoUnit = require('mongo-unit')

mongoUnit.start().then(() => {
  console.log('fake mongo is started: ', mongoUnit.getUrl())
  process.env.DATABASE_URL = mongoUnit.getUrl() // this var process.env.DATABASE_URL = will keep link to fake mongo
  run() // this line start mocha tests
})

after(() => {
  const dao = require('./dao')
  console.log('stop')
  dao.close()
  return mongoUnit.stop()
})
```

Code under test
```javascript
//dao.js
const mongoose = require('mongoose')

const userSchema = new mongoose.Schema({
  name: String,
})
const taskSchema = new mongoose.Schema({
  userId: String,
  task: String,
})

module.exports = {
  init: () => mongoose.connect(process.env.DATABASE_URL),
  close: () => mongoose.disconnect(),
  User: mongoose.model('user', userSchema),
  Task: mongoose.model('task', taskSchema),
}
```
Test data ('data.json' if JSON)
```json
{
  "users": [
    {
      "_id": "56d9bf92f9be48771d6fe5b1",
      "name": "test"
    },
    {
      "_id": "56d9bf92f9be48771d6fe5b2",
      "name": "John"
    }
  ],
  "tasks": [
    {
      "userId": "56d9bf92f9be48771d6fe5b1",
      "task": "do stuff"
    },
    {
      "userId": "56d9bf92f9be48771d6fe5b1",
      "task": "fix stuff"
    }
  ]
}
```
...or Test data ('data.js' -- can be Javascript if you need to use ObjectId, for example)
```javascript
const mongodb = require('mongodb');

module.exports = {
    users: [
        {_id: mongodb.ObjectId('56d9bf92f9be48771d6fe5b1'), name: 'test'},
        {_id: mongodb.ObjectId('56d9bf92f9be48771d6fe5b2'), name: 'John'},
    ],
    tasks: [
        {userId: mongodb.ObjectId('56d9bf92f9be48771d6fe5b1'), task: 'do stuff'},
        {userId: mongodb.ObjectId('56d9bf92f9be48771d6fe5b1'), task: 'fix stuff'},
    ],
}
```

Mocha test
```javascript
//dao.spec.js
const {expect} = require('chai')
const mongoUnit = require('mongo-unit')
const testData = require('./data.json') /* or require('./data.js') if javascript */
const daoUT = require('./dao')
describe('dao', ()=>{

    before(() => daoUT.init())
    beforeEach(() => mongoUnit.load(testData))
    afterEach(() => mongoUnit.drop())

    it('should find all users', () => {
      return daoUT.User.find()
        .then(users => {
          expect(users.length).to.equal(2)
          expect(users[0].name).to.equal('test')
        })
    })

    it('should find all tasks for user 1', () => {
      return daoUT.User.find()
        .then(users => users[0])
        .then(user=>daoUT.Task.find({userId: user._id}))
        .then(tasks => {
          expect(tasks.length).to.equal(2)
          expect(tasks[0].task).to.equal('do stuff')
        })
    })
  })
```

## General info

I was inspired by [dbUnit](http://dbunit.sourceforge.net) library, which is very popular in java world.

> There is alternative library for mocking Mongo: [mockgoose](https://github.com/mockgoose/mockgoose)

## Requirements
It works on Node.js 12+

## Installation
`npm install -D mongo-unit`

## Run test in docker example
`docker build -t mongo-unit .`
`docker run -it mongo-unit`

## API

### `start(opts)`
It starts mongod on one of available port and returns Promise with URL to connect to this db.
`opts` is optional params, you can specify some command line params for mongod:

*  `opts.port` - preferable mongo db port, default: `27017`
*  `opts.dbName` - name of test db, default: `test`
*  `opts.dbpath` - db path, default: `<node_modules/mongo-unit>\.mongo-unit`
*  `opts.verbose` - enable debug logs, default: `false`
*  `opts.version` - specify which version of mongo to download. e.g. `version=v3.6`
*  `opts.useReplicaSet` - specify we want to start the memory server as a `MongoMemoryReplSet` needed to support transactions, default: `false`
*  `opts.storageEngine` - specify the [Mongo storage engine](https://www.mongodb.com/docs/manual/core/storage-engines/) to use (e.g., `wiredTiger`); default: non-replica set `ephemeralForTest`, replica set `wiredTiger`. (Note that as of Mongo 7+, `ephemeralForTest` is no longer supported or allowed, so you will have to specify an option here.)

[mongodb-memory-server](https://github.com/nodkz/mongodb-memory-server) can also be configured via environment variables.
 For instance, `export MONGOMS_DEBUG=1`will activate debug logging in the memory server. See their docs for more information.


### `stop()`
It stops mongod process

### `getUrl()`
Syncronius API returns URL to connect to test db, if test DB is not started it thows an Exception

### `load(data)`
Inserts given data into DB collections, returns Promise. Data can be provided in two formats:

1.  **Simple array of documents (backward compatible):**
    ```json
    {
      "collectionName1":[
        {"field1":"value1"},
        {"field2":"value2"}
      ],
      "collectionName2":[
        {"field3":"value3"},
        {"field4":"value4"}
      ]
    }
    ```

2.  **Object with `indexes` and `documents` (to define required indexes explicitly in fixture data):**
    ```json
    {
      "users": {
        "indexes": [
          { "key": { "email": 1 }, "name": "email_unique_idx", "unique": true },
          { "key": { "name": 1 }, "name": "name_idx" }
        ],
        "documents": [
          { "name": "Test User", "email": "test@example.com" }
        ]
      }
    }
    ```

This object form lets you declare any indexes that the fixture data needs (for example, unique indexes used to test duplicate-key behavior). All indexes for all collections are created first, and only then are the documents inserted, so the indexes are enforced against the fixture data itself.

> **Note:** mongo-unit does **not** read or infer indexes from Mongoose schemas (or any other schema definition). You have to declare the indexes you want in the fixture data explicitly.

If `indexes` or `documents` is provided but is not an array, `load()` rejects with a clear error so that typos such as `indicies` or `document` do not silently leave the collection empty. `createIndexes()` is only called when `indexes` is a non-empty array.

### `clean(data)`
Clear collections based on given data (data format is the same), returns Promise.

### `drop()`
Drops test DB, returns Promise.

### `initDb(data)`
Helper function to load database data into Mongo. Accepts the same data formats as `load(data)`, including the `{ indexes, documents }` object form for declaring required indexes in fixture data.

### `dropDb()`
helper function, clear all db data from mongo
