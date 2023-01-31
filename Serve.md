## 1. Install express
`npm install express`

server.js:
`const express = require("express");`

## 2. Localhost
```
const server = express();

server.get("/", (req, res) => {
  res.end("Hello World");
});
```
