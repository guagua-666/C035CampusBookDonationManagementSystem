<p><h1 align="center">35.基于ssm的校园图书捐赠管理系统</h1></p>

###  获取完整源码和sql数据库文件（完全免费）: 微信: littlepinia88 qq：1104515926
###  所有项目以及源代码本人均调试运行无问题 可支持远程安装部署调试、定制修改、代码讲解

## 项目介绍

35.基于ssm的校园图书捐赠管理系统。根据项目目录中的源码整理：项目类型为JSP / Servlet Web 应用。核心类包括 AdminController、LoginController、UserController、IBookDao、IUserDao、BookServiceImpl。页面包括 login.jsp、index.jsp、book_check0.jsp、book_check1.jsp、book_check2.jsp、book_history.jsp。具体模块见下文。

### 访问与账号

- 登录地址：http://localhost:8080/login.jsp
- 用户：user 123456
- 管理员：admin 123456

### 技术实现

- 前端：JSP / jQuery
- 后端：Spring + SpringMVC + JDBC
- 数据访问：MyBatis
- 项目类型：JSP / Servlet Web 应用

### 核心代码模块

- 核心类：AdminController、LoginController、UserController、IBookDao、IUserDao、BookServiceImpl、IBookService、IUserService、UserServiceImpl、Book、User
- 页面文件：login.jsp、index.jsp、book_check0.jsp、book_check1.jsp、book_check2.jsp、book_history.jsp、edit_userinfo.jsp、user_index.jsp、user_list.jsp、book_donation.jsp

### 主要功能

- 核心处理类 / 入口：AdminController、LoginController、UserController、IBookDao、IUserDao、BookServiceImpl、IBookService、IUserService
- 数据访问与实体：IBookDao、IUserDao
- 页面入口：login.jsp、index.jsp、book_check0.jsp、book_check1.jsp、book_check2.jsp、book_history.jsp、edit_userinfo.jsp、user_index.jsp

### 补充项目介绍

基于ssm的校园图书捐赠管理系统：SSM（Spring+SpringMVC+MyBatis）框架写的一个图书捐赠管理系统，包括用户端和管理员端。前端模板框架使用的是ace-admin，数据库使用MySQL。该系统虽然分了两个用户角色（用户端/管理员端），但是业务逻辑非常简单，还是比较适合学习SSM的同学们。

### 功能介绍

#### 管理员端功能

- 查看用户列表
- 查看、修改、删除待审核的图书
- 查看待用户捐赠的图书
- 查看未通过审核的图书
- 查看捐赠记录
- 信息查看、信息修改、密码修改

#### 用户端功能

- 用户登录
- 查看图书捐赠信息
- 捐赠图书
- 查看图书捐赠记录
- 查看待审核的图书
- 查看已通过审核的图书
- 查看未通过审核的图书
- 信息查看、信息修改、密码修改

## 环境

- <b>IntelliJ IDEA</b>
- <b>Mysql 5.7</b>
- <b>Tomcat 7.0.73</b>
- <b>JDK 1.8</b>

## 运行截图

![](screenshot/1.png)

![](screenshot/2.png)

![](screenshot/3.png)

![](screenshot/4.png)

![](screenshot/5.png)

![](screenshot/6.png)

![](screenshot/7.png)
