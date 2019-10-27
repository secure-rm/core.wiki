<h1 align="center">
  <img src="./assets/secure-rm.png" alt="secure-rm">
  <br>
  Completely erases files by making recovery impossible.
  <br>
</h1>

## Summary

- 📚 [[Standards]]
- ⚙️ [[Custom Standard]]
- 📗 [[Unlink Methods]]
- 📙 [[RmDir Methods]]
- ✨ [[Events]]
- 🚩 [[Troubleshooting - Common issues]]

## The `srm` Object

When you import the library, you can do this in two different ways:
```javascript
const srm = require('secure-rm')
```
And then get the properties:
```javascript
srm.event
srm.Unlink
srm.validIDs
// ...
```
Or you can import each property:
```javascript
import srm, { event, /* ... */, validIDs, Standard } from 'secure-rm'
// Or
const { event, /* ... */, validIDs, Standard } = require('secure-rm')
```

It is structured as follows:

`srm` [\<Function\>] :
The main function, as described [under](#the-srm-function).
- `event` [\<events.EventEmitter\>] : event object to follow the process, See [[Events]];
- `Unlink` [\<Class\>] : the class to create and compile unlink standards. See [[Unlink Methods]];
- `RmDir` [\<Class\>] : the class to create and compile rmDir standards. See [[RmDir Methods]];
- `Standard` [\<Class\>] : the class to create and compile standards. See [[Standards]] and [[Custom Standard]];
- `validIDs` [Array\<String\>] : array containing valid text IDs of standards;
- `standards` [\Object<Standard\>] : the object containing default standards.

## The `srm` Function

**`rm(path[, options] [, callback])`**

- `path` [\<String\>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#String_type) :
  - an absolute path (e.g. `D:\data`, `/d/data`);
  - a relative path (e.g. `./data/file.js`, `../../data`);
  - a [glob pattern](https://www.npmjs.com/package/glob#glob-primer) (e.g. `./*.js`, `./**/*`, `@(pattern|pat*|pat?erN)`).
- `options` [\<Object\>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object) (optional) :
  - `standard` [\<String\>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#String_type) : ID of the standard (default: 'secure');
  - `customStandard` [\<Function\>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) : your own standard to remove a file (if specified, priority over `standard`);
  - `maxBusyTries` [\<Number\>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#Number_type) : number of retries if an error occur;
  - `disableGlob` [\<Boolean\>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#Boolean_type) : allow or not file globbing (default: true).
- `callback` [\<Function\>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function) (if missing, return a promise):
  - returns `err` [\<Error\>](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error) when finished.


[\<Object\>]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object
[\<Class\>]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/class
[\<Function\>]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function
[\<Error\>]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error
[\<string\>]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#String_type
[\<number\>]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#Number_type
[\<boolean\>]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#Boolean_type

[\Object<Standard\>]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object
[\<events.EventEmitter\>]: https://nodejs.org/dist/latest-v12.x/docs/api/events.html
[Array\<String\>]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures#String_type
[glob pattern]: https://www.npmjs.com/package/glob#glob-primer
