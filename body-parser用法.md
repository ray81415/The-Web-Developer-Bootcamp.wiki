**body-parser是用來解析http request的body**

* express的body-parser是middleware，所以必需在http request response之間使用app.use()
```javascript
app.use(bodyParser.urlencoded({extended: true}));
```

* 在app.[http verb](req, res)...的用法  
```javascript
app.[http verb]('[path]', (req, res) => {  
    const body = req.body; // 可以取出被解析的body  
});
```
* 常見的http post的data format共有四種(取自POSTMAN):
  * form-data
  * x-www-form-urlencoded
  * raw (json屬於raw data)
  * binary