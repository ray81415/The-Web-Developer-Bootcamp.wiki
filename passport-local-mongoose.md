**passport-local-mongoose是用來輔助passport-local使用的，由於建立local strategy的code有點冗長，所以有人就把mongoose和passport-local結合，直接從mongoose取得user的data來做認証**

- 在mongoose中插入plugin
  ```javascript
  // user.js(這是user的model)
  const mongoose = require('mongoose');
  const passportLocalMongoose = require('passport-local-mongoose');

  const Schema = mongoose.Schema;

  const UserSchema = new Schema({
      username: String,
      password: String
  });

  UserSchema.plugin(passportLocalMongoose); //這一行是插入passport-local-mongoose這個plugin

  const User = mongoose.model('user', UserSchema);

  module.exports = User;
  ```

- passport使用流程的四五六步即是搭配passport-local-mongoose使用
  ```javascript
  // app.js
  app.use(session({...}));
  app.use(passport.initialize());
  app.use(passport.session());
  // User是從user.js require進來使用
  passport.use(new localStrategy(User.authenticate())); // 用user data做認証
  passport.serializeUser(User.serializeUser()); // 用user data做序列化
  passport.deserializeUser(User.deserializeUser()); // 用user data做解序列化

  ```