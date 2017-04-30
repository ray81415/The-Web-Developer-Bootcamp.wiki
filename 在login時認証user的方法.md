**passport主要利用passport.authenticate()當作middleware進行login認証**
- successRedirect認証成功後redirect
- failureRedirect認証失敗後redirect
- successFlash代表認証成功的flash
- failureFlash代表認証失敗的flash
```javascript
// LOGIN ROUTE
router.get('/login', (req, res) => {
    res.render('login');
});

router.post('/login', passport.authenticate('local', {
    successRedirect: '/campgrounds',
    failureRedirect: '/login',
    successFlash: 'Welcome back~XD',
    failureFlash: 'Username or password is wrong!'
}), (req, res) => {});
```