## 注解说明

### @Entity

使用在需要映射的实体类上，框架只会处理有此注解的实体类。

### @Table(name='table_ame')

使用在需要映射的实体类上，属性name为表名，不提供name的时候将自动使用类名作为表名。（表名的命名规范是全部小写，下划线分割：如class名为 `UserInfo` 表名自动是 `user_info`) 

### @Id

使用在需要映射成表主键的成员变量上，主键支持 `int` `long` `String` 类型。

### @GeneratedValue

使用在需要映射成表主键的成员变量上，

属性`strategy`为主键的生成策略：

1. `AUTO` 主键自增
2. `UUID` 主键使用UUID随机生成

### @Column(name="column_ame")

使用在需要映射的成员变量上

属性`name`为表列名，不提供name的时候将默认使用变量名作为列名（一样会转成全部小写，下划线分割的命名规范）

属性`unique`对于SQL里面的UNIQUE

属性`nullable`对应SQL里面的NOT NULL

属性`length`对于SQL里面的长度限制

其他属性请参考JPA。

### @NotColumn

使用在不需要映射的成员变量上，因为框架会将需要实体类的所有成员变量都进行映射，使用了该注解告诉框架这个字段不需要在表中持久化，则在建表时忽略该字段。

### @Repository

使用在自己编写的DAO上面，表示该DAO是需要框架来生成实现类的代码。

### @Query

使用在DAO的方法上面，表示这个方法不需要自动生成，自定义SQL查询。

属性`value`为自定义查询的SQL语句。

目前仅支持原生SQL，今后将支持在HSQL语法。

### 其他注解

今后将陆续开始支持 `OneToOne` `OneToMany` `ManyToOne` `ManyToMany` 等JPA的注解。