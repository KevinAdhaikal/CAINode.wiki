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
(async function() {
    const client = new (await import("cainode")).CAINode();
    await client.login("Your token");
    console.log("Logged in!");
    await client.logout();
})()
```
- TypeScript/ESM
```ts
import {CAINode} from "cainode"
// import {CAINode} from "npm:cainode@latest"; for Deno

const client = new CAINode();

await client.login("Your token");
console.log("Logged in!");
await client.logout();
```