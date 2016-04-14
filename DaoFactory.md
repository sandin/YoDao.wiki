## DaoFactory工厂类

### 自动生成的DAO

实现类

默认情况下，框架会根据你写的dao的包名和类名来生成实现类的包名和类名。

例如，你的Dao为：

```java
com.your.test.dao.UserDao
```

那么生成的实现类名为：

```java
com.your.test.dao.impl.UserDaoImpl
```

在android studio里，自动的生成的代码在项目根目录　`build/source/apt/debug` ，这个目录由插件决定，eclipse上可以配置。

### 实例化DAO

框架推荐不直接调用和实例化自动生成的Impl类，而应该使用 `DaoFactory` 来实例化Dao，例如：

```java
UserDao userDao = DaoFactory.create(UserDao.class, mSQLiteOpenHelper);
```

今后将支持通过注解来定义生命周期以支持对于指定Dao可选性的单例模式。目前所有Dao都默认非单例。
