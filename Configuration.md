Debug-mode, as well as all of Pageant's other configuration settings can be defined - either at instantiation:-

```javascript
const console = new Pageant({debug: true});
```    

Or with the settings in fixed config file:-

```javascript
const console = new Pageant({config: "./conf/pageant.json"});
``` 

Or "on-the-fly" during operation:-

```javascript
console.config.debug = false;
```    
   