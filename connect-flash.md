**connect-flash主要是在網頁redirect時，在頁面show出一次性的訊息**

* connect-flash是midleware所以一樣要使用app.use()

* 其用法是在redirect之前在request加上flash訊息，最後在redirect的網址render出訊息

```javascript
// redirect之前
app.[http verb]('[path]', (req, res) => {
    req.flash('[key]', '[value]');
    res.redirect([path]);
});

// redirect之後
app.[http verb]('[path]', (req, res) => {
    res.render([path], {message: req.flash('[key]')});
});
```