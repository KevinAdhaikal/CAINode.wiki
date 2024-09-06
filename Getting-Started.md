# Install
To install CAINode, you can simply do
- using NPM (Node Package Manager)
```
npm install -g cainode
```
- Using Deno
```
import CAINode from "npm:cainode@latest";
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