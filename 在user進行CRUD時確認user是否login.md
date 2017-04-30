**這裡需使用middleware**

- 以post campground為例
```javascript
// isLogin是middleware，用來確認user是否login
middleware.isLogin = (req, res, next) => {
    // req.isAuthenticated()是passport提供用來確認user是否login的方法
    if (req.isAuthenticated()) return next();
    req.flash('error', 'You need to Login First!');
    res.redirect('/login');    
}

// CREATE ROUTE
router.post('/', isLogin, (req, res) => {
    const newCampground = req.body;
    newCampground.author = {id: req.user._id, username: req.user.username};
    Campground.create(newCampground)
        .then((newCampground) => {
            req.flash('success', 'Successfully Create new campground^^');
            res.redirect(`/campgrounds`);
        });
});
```