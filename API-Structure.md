# API Structure

Taking cues from [generator-feathers][generator-feathers] (what
[feathers-cli][feathers-cli] wraps into an interactive shell with
[vorpal][vorpal])

*side note: vorpal's site is awesome. animated html >>> gifs!*

The basic structure the feathers CLI provides us with, with some small
modifications: *(ignoring `test` for now)*

- `default.json` -> `default.js` with `envalid`

```
.
├── config
│   └── default.js
├── package.json
└── src
    ├── app.js
    ├── hooks
    │   └── index.js
    ├── index.js
    ├── middleware
    │   ├── index.js
    │   ├── logger.js
    │   └── not-found-handler.js
    └── services
        ├── authentication
        │   └── index.js
        ├── feed
        │   ├── hooks
        │   │   └── index.js
        │   └── index.js
        ├── index.js
        ├── messages
        │   ├── hooks
        │   │   ├── index.js
        │   │   ├── process.js
        │   │   └── restrict-to-sender.js
        │   ├── index.js
        │   └── messages-model.js
        ├── posts
        │   ├── hooks
        │   │   └── index.js
        │   └── index.js
        ├── replies
        │   ├── hooks
        │   │   └── index.js
        │   └── index.js
        └── user
            ├── hooks
            │   ├── gravitar.js
            │   └── index.js
            ├── index.js
            └── user-model.js
```

[generator-feathers]: https://github.com/feathersjs/generator-feathers
[feathers-cli]: https://github.com/feathersjs/feathers-cli
[vorpal]: http://vorpal.js.org/

## `./src/services`

#### `./src/services/index.js`

Calls `app.configure` on each service.

### `./src/services/service`

Generic structure of a service is:

```
├── messages
│   ├── hooks
│   │   ├── index.js
│   │   ├── process.js
│   │   └── restrict-to-sender.js
│   ├── index.js
│   └── messages-model.js # see change
```

Issue with this structure is that models are stored locally to their services,
which complicates the proper setup of [associtations][sequelizeassociations].
Models need to only `Model.sync()` once their associations have been prepared.
Since the feathers-cli places each model within its route, this means that to
prepare an association between `Model1` and `Model2`, we need to do something
along the lines of:

*./src/services/model1/model1-model.js*
```javascript
const Sequelize = require('sequelize')

module.exports = function() {
    const app = this // app.configure(thingy()) will .bind(app) on thingy

    const sequelize = app.get('sequelize')
    const Model2 = require('../model2/model2-model.js')(sequelize)

    const Model1 = sequelize.define({
        something: Sequelize.STRING
    })

    Model1.hasMany(Model2, { as: 'ModelIIs' })

    Post.sync()
    // for whatever reason, this is not sufficent to properly add the model1_ids column to Model1
    // something to do with models being evaluated before their associations are set?
    // see: https://github.com/feathersjs/generator-feathers/issues/94
}
```

[sequelizeassociations]: http://sequelize.readthedocs.io/en/v3/docs/associations/

So, the alternative is to declare models within their own folder, have them
added to the "app getters", so that `app.get('models')` will return an Object
of models, keys being their name (which should be same as filename - *case*?),
and values being an instance of that model. The only time these models object
is available is after a DB initialization and setup of all associations.

Then we can simply pull in models in our services:

*./src/services/model1/index.js*
```javascript
module.exports = function() {
    const app = this

    const { Model1 } = app.get('models')

    app.use('/model1', {
        // ...
    })
}
```
