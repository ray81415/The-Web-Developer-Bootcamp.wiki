**ejs是一種template language可以將前端的html、css用javascript改寫，好處是可以在html裡面加入邏輯判斷，精減html的程式碼**

- <%= [data] %>
  - 從後端傳入data，使其在前端render
- <% [邏輯判斷] %>
  - 寫入JS code
- <% include [path] %>
  - include重複的html到ejs，使重複的code只需要寫一次

```html
<!-- post.ejs -->
<%include partials/header%> <!-- 引入重複的html(header) -->
<h1>These are posts</h1>

<% for (let i = 0; i < posts.length; i++){%> <!-- <%%>裡面可以寫JS code，EX: for迴圈 -->
    <li><%= posts[i].title %> - <strong><%= posts[i].author %></strong></li>
<% } %>
<%= dir %> <!-- 從後端傳入variable dir，使其在前端render -->
<%include partials/footer%>
```

```javascript
// app.js
app.get('/posts', (req, res) => {
    const posts = [
        {title: 'XD', author: 'Ray'},
        {title: 'Good~', author: 'Ray'}
    ];
    res.render('posts', {posts, dir: __filename}); // 將dir傳至post.ejs進行render
});
```