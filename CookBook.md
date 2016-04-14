# YoDao Cookbook
## 使用说明

基本使用是和dagger一样，这里仅描述android studio的使用方式：

### 1. 修改gradle配置

在 `build.gradle` 文件加入一下配置：

```groovy
apply plugin: 'com.neenbedankt.android-apt'

// ...

buildscript {
	dependencies {
    	classpath 'com.neenbedankt.gradle.plugins:android-apt:1.8'
	}
}

repositories {
    jcenter()
    maven { url 'https://dl.bintray.com/sandin/maven/' }
}

dependencies {
	compile 'com.lds:yodao:0.2.1'
  	apt 'com.lds:yodao-compiler:0.2.1'
}
```

NOTE: 目前使用bintray的maven源，以后将上传jcenter

### 2. JavaBean增加注解

```Java
import com.yoda.yodao.annotation.Column;
import com.yoda.yodao.annotation.GeneratedValue;
import com.yoda.yodao.annotation.GenerationType;
import com.yoda.yodao.annotation.Id;

@Entity
@Table(name="user")
public class User implements Serializable {

    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private long id;

    @Column
    private String name;

    @Column(name = "age")
    private int age;

    public User() {
    }

  	// Getter & Setter
    // ...
}
```

这里使用的注解和JPA一模一样，只是应该android里面没有 `javax.persistence `包，所以所有的注解都放置在 `com.yoda.yodao.annotation` 包下，但注解类是一样的，因此和是用了JPA标准的实体类是完全兼容的。

这里注意Getter&Setter方法的命令必须完全遵循POJO的命名规范，否则会编译不过。

### 3. DAO的定义

这里设计和Spring Data JPA框架一样，只要定义个 `interface` ，并继承 `YoDao` 即完成了Dao的工作，框架会根据这个接口的定义自动生成实现类的代码。

例如：

```Java
public interface UserDao extends YoDao<User, Long> {

    User findOneByName(String name);

    List<User> findListByNameAndAge(String name, int age);

    List<User> findListOrderByAge();

    List<User> findListOrderByAgeDesc();
    
    long countByAge(int age);

}
```

YoDao的两个泛型：

1. T，映射的实体类
2. ID，主键PK的类



### 4. 在数据库里建表

框架已经将所有实体对应的table的建表SQL都生成了，只需要在建表的时候调用：

```java
public class MySQLiteOpenHelper 
			extends android.database.sqlite.SQLiteOpenHelper {
  
    @Override
    public void onCreate(SQLiteDatabase db) {
        DaoFactory.create(HairDao.class, null).onCreateTable(db);
    }

    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
        DaoFactory.create(HairDao.class, null).onUpgradeTable(db, oldVersion, newVersion);
        onCreate(db);
    }
    
}
```

在修改实体类以后（如增加字段），只需要重新build一下，重建表的时候表的数据结构就会变化。

 

### 5. 使用你的Dao

```Java
UserDao userDao = DaoFactory.create(UserDao.class, mSQLiteOpenHelper);

// insert
User user = new User();
user.setName("Jack");
user.setAge(23);
userDao.save(user);

// update
user.setName("New Name");
userDao.update(user);

// query
List<User> users = userDao.findAll();
user = userDao.findOne(user.getId());

// delete
userDao.delete(user); 
```
