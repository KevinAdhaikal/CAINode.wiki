# Install
To install CAINode, you can just simply do
```
npm install -g cainode
```
# Example code
- CommonJS
```js
const CAINode = require("cainode");
const client = new CAINode();

(async function() {
    await client.login("Your token")
    console.log("Logged in!")
    await client.logout();
})()
```