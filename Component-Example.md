Our modules should look like this:

```js
/* use es6 */

export default class DataProcessorExample() {
  constructor(opts) {
    /* initialize */
  }

  doSomethingToData(data, next) {
    /* process the data */
    next(errors, processedData);
  }
}
```