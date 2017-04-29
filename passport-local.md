**passport-local是passport的其中一種strategy，用來對帳號密碼做認証**

- 它是屬於passport使用流的的第四步，建立strategy
  ```javascript
  app.use(session({...}));
  app.use(passport.initialize());
  app.use(passport.session());
  passport.use(new localStrategy(User.authenticate())); //本結重點第四步，這邊有搭配passport-local-mongoose使用，所以還需參考passport-local-mongoose
  passport.serializeUser(User.serializeUser());
  passport.deserializeUser(User.deserializeUser());
  ```
