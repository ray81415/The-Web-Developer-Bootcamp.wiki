**passport是nodejs用來做身份認証的機制的module，passport提供多種認証策略供使用者選擇使用**

* 基本使用流程(Yelpcamp有使用session，也可不使用)
  1. 建立web seesion
  2. 初始化passport
  3. 建立passport session
  4. 建立strategy
  5. 將session序列化(做出session ID)
  6. 將session解序列化

* 在nodejs裡實現使用流程
  ```javascript
  app.use(session({...}));
  app.use(passport.initialize());
  app.use(passport.session());
  passport.use(new [Strategy]);
  passport.serializeUser(User.serializeUser());
  passport.deserializeUser(User.deserializeUser());
  ```