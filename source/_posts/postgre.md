---
title: MySql 搭配MyBatisPlus转Postgres遇到的一些问题
author: stan
date: 2026-12-02 13:21:31
tags: [postgres, mysql, mybatis-plus, delete]
index_img: /images/index_img/postgres.png
---

## 与MyBatisPlus的兼容问题
### 问题背景

MyBatis-Plus `3.5.9+` 版本内置的 `selectOne(Wrapper)` 底层采用**游标（Cursor）查询**实现。
在搭配 PostgreSQL JDBC 驱动使用时存在兼容性问题：游标对应的 `ResultSet` 关闭后，PostgreSQL 会同步关闭底层 `Statement`，抛出异常：

> 
> `statement has been closed`

### 解决方案

重写 `selectOne` 方法，放弃游标查询逻辑，改为基于 `selectList` 实现，**对外语义保持和原生 selectOne 完全一致**：

1. 无数据：返回 `null`
2. 多条数据且 `throwEx = true`：抛出 `TooManyResultsException`
3. 多条数据且 `throwEx = false`：返回第一条记录

### 代码实现

```
/**
 * 重写 MyBatis-Plus 的 selectOne(Wrapper) 方法
 *
 * 原因：MyBatis-Plus 3.5.9+ 的 selectOne 内部使用 Cursor（游标）查询，配合 PostgreSQL 驱动时，
 * 游标 ResultSet 关闭后 PG 会关闭底层 Statement，导致 "statement has been closed" 报错。
 * 这里改为基于 selectList 实现，语义保持一致（多条时抛 TooManyResultsException），绕开游标路径。
 */
@Override
default T selectOne(Wrapper<T> queryWrapper) {
    return selectOne(queryWrapper, true);
}

@Override
default T selectOne(Wrapper<T> queryWrapper, boolean throwEx) {
    List<T> list = selectList(queryWrapper);
    if (CollUtil.isEmpty(list)) {
        return null;
    }
    if (throwEx && list.size() > 1) {
        throw new TooManyResultsException("Expected one result (or null) to be returned by selectOne(), but found: " + list.size());
    }
    return list.get(0);
}
```


## 删除语法的问题

### MySql按条件删除，基于MyBatisPlus

```java
DELETE FROM infra_api_access_log WHERE create_time < #{createTime} LIMIT #{limit};

```


### Postgres按条件删除，基于MyBatisPlus
```java
"DELETE FROM infra_api_access_log WHERE id IN " +
            "(SELECT id FROM infra_api_access_log WHERE create_time < #{createTime} LIMIT #{limit}" +
            " FOR UPDATE SKIP LOCKED)"
```

### 主要区别
PostgreSQL **不支持 `DELETE … LIMIT`**，如需按条数限制删除，一般用 `IN + 子查询` 实现；
`FOR UPDATE SKIP LOCKED` 是 PG 原生支持的并发安全取删语法，MySQL 9.0+ 才提供该能力。
