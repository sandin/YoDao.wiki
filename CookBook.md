# YoDao Cookbook

## 安装说明

安装的方法和butterKnife设置一样，可参考 http://jakewharton.github.io/butterknife/ide-eclipse.html .

1. 将 `yodao.jar` 加入项目的 `libs` 目录下。
2. 在 `eclipse` 中的项目设置(Properties)里设置 `Java Compiler` - `Annotation Processing` - `Enable project specific settings` 勾上。
3. 在 `Java Compiler` - `Annotation Processing` - `Factory Path` - `Enable project specific settings` 勾上，然后点击 `Add JARs..` 选择 `libs` 目录下的 `yodao.jar` . 

NOTE：如果eclipse里面没有 `Annotation Processing` 则需要安装官方插件 `Eclipse Java Development Tools` )

## 使用说明

Step 1. 编写你的实体类(Model), 并使用类似 JPA( `Java Persistence API` ) 的形式写注解来映射表结构.

```java
package com.yoda.yodao.test.model;

import com.yoda.yodao.annotation.Column;
import com.yoda.yodao.annotation.Entity;
import com.yoda.yodao.annotation.GeneratedValue;
import com.yoda.yodao.annotation.GenerationType;
import com.yoda.yodao.annotation.Id;
import com.yoda.yodao.annotation.Table;

@Entity
@Table(name = "sys_user")
public class User {

	@Id
	@GeneratedValue(strategy = GenerationType.AUTO)
	private long id;

	@Column(name = "name")
	private String name;

	@Column(name = "age")
	private long age;

	private String privateField;

	public User() {

	}

	public long getId() {
		return id;
	}

	public void setId(long id) {
		this.id = id;
	}

	public String getName() {
		return name;
	}

	public void setName(String name) {
		this.name = name;
	}

	public long getAge() {
		return age;
	}

	public void setAge(long age) {
		this.age = age;
	}

	public String getPrivateField() {
		return privateField;
	}

	public void setPrivateField(String privateField) {
		this.privateField = privateField;
	}

	@Override
	public String toString() {
		return "User [id=" + id + ", name=" + name + ", age=" + age
				+ ", privateField=" + privateField + "]";
	}

}
```

NOTE：因为android没有 `Java Persistence` ( `javax.annotation` ) 包, 所以Yodao提供和其一模一样的 `API` , 因此写法完全兼容 `JPA` .

NOTE: model的字段命名规则应该遵循驼峰形式，而setter和getter方法 **必须** 遵循驼峰形式，例如字段名为 `userName` 或 `user_name` ，那么getter方法必须为 `getUserName()` , setter方法也必须为 `setUserName()` 。  

Step 2. 编写你的DAO，默认可以直接写成接口( `interface` ).

```java
package com.yoda.yodao.test.dao;

import java.util.List;

import com.yoda.yodao.YoDao;
import com.yoda.yodao.annotation.Repository;
import com.yoda.yodao.test.model.User;

@Repository
public interface UserDao extends YoDao<User> {
	
	List<User> findByNameAndAgeOrderByAge(String name, int age);

	User findOneByNameGroupByNameOrderByAge(String name);
	
	int deleteByName(String name);

}
```

首先，你必须用 `Repository` 标记，YoDao才会帮你生成这个Dao的实现类，例如 `com.yoda.yodao.test.UserDao` 的实现类会被放置在  `com.yoda.yodao.test.dao.impl` 包下 , 并命名为 `UserDaoImpl.java` . (源码会生成在 `.apt_generated` 目录中）

然后里面写的方法名使用类似于 `Spring Data JPA` 的形式（http://projects.spring.io/spring-data-jpa/).

例如:

1. `findOneByName(Sring name)` 等同于 `select from user where name = ?`
2. `findOneByNameAndAge(String name, int age)` 等同于 `select from user where name = ? and age = ?`
3. `findOneByNameOrderByAge(Sring name)` 等同于 `select from user where name = ? order by age`
4. `findOneByNameGroupByName(Sring name)` 等同于 `select from user where name = ? group by name`

字段名必须和实体类的字段名一致（并使用驼峰形式），这样Yodao就会帮你去写实现的方法。

Step 3. 建表, 使用DaoFactory提供的建表回调方法，在建表的时候自动建立所映射的所有表。

```java
    private class MySQLiteOpenHelper extends SQLiteOpenHelper {

        public MySQLiteOpenHelper(Context context) {
            super(context, DATABASE_NAME, null, DATABASE_VERSION);
        }

        @Override
        public void onCreate(SQLiteDatabase db) {
            DaoFactory.onCreateTable(db);
        }

        @Override
        public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
            DaoFactory.onUpgradeTable(db, oldVersion, newVersion);
            onCreate(db);
        }
    }
```


Step 4. 实例化Dao，因为Dao的实现类是由Yodao自动生成的，你可以直接使用 `new UserDaoImpl()` 来实例化，但推荐使用Yodao提供的工厂类来实例化，传入你写的Dao即可。

```java
UserDao userDao = DaoFactory.create(UserDao.class, openHelper);
```

这样你就可以直接使用你写在DAO里面的方法，以及 `YoDao` 的 API。