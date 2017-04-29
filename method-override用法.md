**method-overrode是用來修改http POST method的套件**

> 由於html form只提供get、post兩種method，所以當我們想要使用put或delete時，必需先使用post method再使用method-override修改http post使其成為put或delete。

* method-override是middleware所以要用app.use()  
```javascript
app.use(methodOverride('_method'));
```

* method-override有兩種寫法，一種是query value(上述寫法)，一種是將override寫進request header。query value是將override的資訊寫在url傳送出去，header則是將override的資訊寫入request header。

* query value的url寫法http://......?_method=[http verb]
