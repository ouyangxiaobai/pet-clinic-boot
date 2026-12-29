# 宠物医院管理系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/44533) · [GitHub](https://github.com/ouyangxiaobai/pet-clinic-boot) · [Gitee](https://gitee.com/asdfasdasdfe/pet-clinic-boot)

项目使用 Spring Boot、MyBatis 和 Thymeleaf，包含前台与后台。业务涉及宠物档案、预约、问诊、寄养和商品管理。公开版使用主工程及其对应的 45 张空表。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 宠物医院门户

![宠物医院门户](docs/1.png)

### 商品分类与浏览

![商品分类与浏览](docs/2.png)

### 购物车明细

![购物车明细](docs/3.png)

### 后台工作区

![后台工作区](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 45 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE db_pethospital CHARACTER SET utf8mb4;
USE db_pethospital;
SOURCE schema.sql;
~~~

## 部署应用

使用 JDK 8 和 Maven。在 [开发配置](src/main/resources/application-dev.yml) 中填写本地数据库账号，按各项 ImageFilePath 创建可写目录。仅保留 dev 环境。根目录执行 `mvn spring-boot:run`，访问 `http://localhost:8081/`。上传图片和原业务数据未随库发布。

请勿将本机数据库口令提交到仓库。

## 功能检查

使用虚构顾客和宠物建立测试档案，提交预约并在管理端查询。随后添加一件测试商品，查看购物车中数量与金额是否一致。

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
