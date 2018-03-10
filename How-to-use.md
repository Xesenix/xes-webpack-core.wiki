You can use this library same like you would use webpack:

_webpack.conf.js_
```js
const { scaffoldConfig } = require('xes-webpack-core');
module.exports = (env) => {
  const config = scaffoldConfig(env);
  // add anything you need to config - its webpack configuration object 
  // preconfigured with assets loaders and some plugins
  return config;
}
```