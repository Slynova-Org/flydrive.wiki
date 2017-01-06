AdonisJs is one of the best framework in Node.js at this time. Practical, Reliable and Productive.

You may want to use this package with AdonisJs. To do it, you will need to create a provider and then register it in `bootstrap/app.js`.

```javascript
'use strict'

const FlyDrive = require('node-flydrive')
const ServiceProvider = require('adonis-fold').ServiceProvider

class FlyDriveProvider extends ServiceProvider {

  * register () {
    this.app.singleton('Slynova/FlyDrive', function (app) {
      const Config = app.use('Adonis/Src/Config')
      return new FlyDrive(Config.get('storage'))
    })
  }

}
```

Then you must have a configuration file. You need to copy paste the [configuration's stub](https://github.com/Slynova-Org/node-flydrive/blob/master/tests/stubs/config.js) and paste it in `config/storage.js`.

Then you will be able to use this package by requiring `Slynova/FlyDrive` in your code.

```javascript
'use strict'

const FlyDrive = use('Slynova/FlyDrive')

class MyController {

  * index (request, response) {
    const file = yield FlyDrive.get('ToDownloadFile.pdf')
  }

}
```
