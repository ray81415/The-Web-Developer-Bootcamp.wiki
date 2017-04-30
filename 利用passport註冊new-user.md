# 重點在註解

```javascript
// REGISTER ROUTE
router.get('/register', (req, res) => {
    res.render('register');
});

router.post('/register', (req, res) => {
    const newUser = new User({username: req.body.username});
    // User.register(user,password,cb)是passport-local-mongoose提供的register function
    User.register(newUser, req.body.password, (err, account) => {
        if (err) {
            req.flash('error', err.message);
            res.redirect('/register');
        } else {
            // 註冊成功後，用passport.authenticate('local')進行user的認証
            // local是我們選擇的認証strategy，passport.authenticate()是function，一般會用做login的middleware
            passport.authenticate('local')(req, res, () => {
                req.flash('success', `Welcome to the Yelp Camp ${account.username}~^^`);
                res.redirect('/campgrounds');
            });
        }
    });
});
```