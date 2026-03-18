# 1. SQL

![](./img/01.png)

## 1. DDL

### 0. 启动停止

net start mysql80	启动<br>net stop mysql80	停止<br>mysql -u root -p	连接客户端<br>

### 1. 数据库操作：

show databases;<br>use database;<br>select database;						显示当前数据库<br>create database [if not exists] 数据库名;<br>drop database [if exists] 数据库名;

### 2. 表操作：

show tables;<br>desc 表名;<br>show create table 表名;					显示此表的全部信息<br>create table 表名 (<br>字段 字段类型 [comment '标注'],<br>字段 字段类型 [comment '标注'],<br>字段 字段类型 [comment '标注']<br>) [comment '标注'];<br>drop table [if exists] 表名;<br>alter table 表名 add 字段 字段类型;<br>alter table 表名 drop 字段;<br>alter table 表名 modify 字段 新的字段类型;<br>alter table 表名 change 旧字段 新字段 新字段类型;<br>alter table 表名 rename to 新表名;

## 2. DML

### 1. 添加

insert into 表名 (字段1, 字段2, 字段3, 字段4...)<br>values (值1, 值2, 值3, 值4...),<br>	   (值1, 值2, 值3, 值4...);

### 2. 修改

update 表名 set 字段1 = 值1, 字段2 = 值2, 字段3 = 值3 [where 条件];

### 3. 删除

delete from 表名 [where 条件];

## 3. DQL

### 1. 基本查询

![](./img/02.png)

### 2. 条件查询

![](./img/03.png)

### 3. 聚合函数

![](./img/04.png)

### 4. 分组查询

![](./img/05.png)

执行顺序：FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY `→` LIMIT

编写顺序：SELECT -> FROM -> WHERE -> GROUP BY -> HAVING -> ORDER BY -> LIMIT

### 5. 排序查询

![](./img/06.png)

### 6. 分页查询

![](./img/07.png)

## 4. DCL

### 1. 管理用户

![](./img/08.png)

### 2. 权限控制

![](./img/10.png)

# 2. 函数

### 1. 字符串函数

![](./img/11.png)

### 2. 数值函数

![](./img/12.png)

### 3. 日期函数

![](./img/13.png)

### 4. 流程函数

![](./img/14.png)

# 3. 约束

![](./img/15.png)

![](./img/16.png)

![](./img/17.png)

# 4. 多表查询

### 1. 多表关系

一对多/多对一，多方创建dept_id<br>多对多，中间表

### 2. 内连接

![](./img/18.png)

### 3. 外连接

![](./img/19.png)

### 4. 自连接

![](./img/20.png)

### 5. 子查询

1. 标量子查询
2. 行子查询
3. 列子查询
4. 表子查询

```sql
select e.name, e.age, d.name from emp e inner join dept d on dept_id = d.id where e.age < 30;
```

# 5. 事务

### 1. 事务操作

![](./img/22.png)

![](./img/23.png)

### 2. 事务四大特性

1. 原子性A
2. 一致性C
3. 隔离性I
4. 持久性D

### 3. 并发事务

![](./img/24.png)