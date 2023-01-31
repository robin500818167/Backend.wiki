## 1. Basic routing
```
server.get("/about", (req, res) => {
  res.end("About me");
});
```

## 2. Error handling
```
server.get("*", (req, res) => {
  res.end("404 Error - Page not found");
});
```

## 3. Serve
`server.use('/static', express.static('public'));`