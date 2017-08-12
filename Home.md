**node-flydrive** is a framework-agnostic JavaScript package to manage storage with a fluent API in Node.js.

## Getting Started

This package is available in the Node Package Repository.<br>
It can easily be installed with `npm` or `yarn`.

```bash
$ npm i --save @slynova/flydrive
# or
$ yarn add @slynova/flydrive
```

When you require the package in your file, it will give you access to the `StorageManager` class.<br>
This class is a facade for the package and should be instantiated with a [configuration object](https://github.com/Slynova-Org/node-flydrive/blob/master/tests/stubs/config.js).

```javascript
const StorageManager = require('@slynova/flydrive')
const storage = new StorageManager(config)
```

## Framework Integration

* [AdonisJs](https://github.com/Slynova-Org/node-flydrive/wiki/How-to-use-it-with-AdonisJs)