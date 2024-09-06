# Install
To install CAINode, you can simply do
- using NPM (Node Package Manager)
```
npm install -g cainode
```
- Using Deno
```ts
import CAINode from "npm:cainode@latest";
```
- Using Bun.JS
```
bun install cainode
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