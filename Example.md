## Initialization
In your bundle extension js add the following code to initialize ``OBSUtility``:
```js
const {OBSUtility} = require('@nodecg-obs/utility');

module.exports = function (nodecg) {
    new OBSUtility(nodecg);
}
```

## Connection
Then to connect use this in script section of your bundle dashboard or graphics page :
```js
nodecg.sendMessage('obs:connect', {
    ip: "localhost",
    port: 4444,
    password: "myawesomepassword"
}, (err, res) => {
    if (err) nodecg.log.error(err.message);
    if (res) nodecg.log.info(res);
});
```

## Disconnection
```js
nodecg.sendMessage('obs:disconnect', (err, res) => {
    if (err) nodecg.log.error(err.message);
    if (res) nodecg.log.info(res);
});
```