# Register a custom driver

You may want to register your own driver or overwrite one.

You are able to do that by calling the `extend` method on the `StorageManager` class.

> **NOTE:** Your driver should follow the API of [the Storage class](https://github.com/Slynova-Org/node-flydrive/blob/master/src/Storage.js).

```javascript
const Storage = require('@slynova/flydrive/Storage')
const StorageManager = require('@slynova/flydrive')
const MyAwesomeDriver = require('./myCustomDriver')

const storage = new StorageManager(config)

storage.extend('myDriver', config => {
  return new Storage(
    new MyAwesomeDriver(config)
  )
})
```

Then you can use it as a driver name in the configuration.


```javascript
// config.js
'disks': {

  'local': {
    'driver': 'myDriver',
    'root': process.cwd()
  },

  // ...

}
```