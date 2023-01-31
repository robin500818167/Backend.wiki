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
![Screenshot Localhost](https://github.com/robin500818167/Backend/blob/main/static/images/Schermafbeelding%202023-01-31%20om%2015.44.48.png)