## DAO的写法

### 自定义Dao

一般情况下，自定义的 `dao` 只需要写一个空的　`interface` 然后继承 `YoDao`接口即够用了，因为接口里实现了大量增删改查的API。

例如：

```java
public interface UserDao extends YoDao<User, Long> {

}
```

注意：两个泛型不要搞反了，第一个是实体类，第二个是主键。今后框架将会校验，目前还没有。

### 方法的定义

对于接口无法满足的时候，则可以通过定义接口的方法来实现，这里必须按照指定的约定来写方法名，框架则会按照方法的定义来帮你实现。

以下列出所有支持的方法：

#### WHERE

```java
User findOneByName(String name);
// SQL: select * from user where name = ? limit 1

// AND
List<User> findListByNameAndAge(String name, int age);
// SQL: select * from user where name = ? and age = ?

// OR
List<User> findListByNameOrAge(String name, int age);
// SQL: select * from user where name ? or age = ?
```

#### GROUP BY
```java
List<User> findListByNameGroupByAge(String name);
// SQL: select * from user where name = ? group by age;

// HAVINGS
// 暂不支持
```

#### ORDER BY
```java
List<User> findListOrderByAge();
// SQL: select * from user order by age

List<User> findListOrderByAgeDesc();
// SQL: select * from user order by age DESC
```

#### UPDATE
```java
int updateByName(User user, String name);
// SQL: update user ... where name = ?
```

####  DELETE
```java
int deleteByName(String name);
// SQL: delete from user where name = ?
```

####  COUNT
```java
long countByAge(int age);
```

#### 原生SQL
```java
@Query(value= "select * from user where name = ?")
User findByUsername(String username);
```



#### 关键要点：

1. 所有SQL的关键字都有意义，不能随便将其放置在方法名中，如 `BY` `Order` `Where` 等。
2. 注意字段名的命名规范，这里会将字段名转成和字段名一样的命名规范，即全部小写，下划线分词，例如　`findByUserName` 那么则直接使用 `where user_name = ?`的SQL来查找，并且会使用 `setUserName()` 和　`getUserName()` 方法来设值和取值。Java的字段名和方法名都保持驼峰命名法，数据库的表名和列名都按全部小写，下划线分割的命名法。

#### 方法的参数

方法的参数的个数和顺序必须和方法定义的查询保持一致。

#### 方法的返回值

方法的返回值类型只能是：　

1. `T`  find语句
2. `List<T>`　find语句
3. `boolean`　exists语句
4. `long`　count语句
5. `int`　delete语句
