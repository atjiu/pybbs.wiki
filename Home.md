# 如何开始

**README里也有介绍**

## 开发版部署

- git clone https://github.com/tomoya92/pybbs.git
- 修改配置文件 src/main/resources/application.yml 里的配置项
- 创建数据库 pybbs-springboot
- 运行PybbsApplication.java里的main方法
- 启动项目后表是自动创建的，然后将 pybbs-springboot.sql 导入数据库
- 浏览器 http://localhost:8080/
- 默认帐户 tomoya 123123
- 打jar包运行

## 打jar包运行

- git clone https://github.com/tomoya92/pybbs.git
- 修改配置文件 src/main/resources/application.yml 里的配置项
- 创建数据库 pybbs-springboot
- 运行 mvn package 命令，生成jar包，位置在 target/pybbs.jar
- 运行 java -jar pybbs.jar 即可启动服务
- 启动项目后表是自动创建的，然后将 pybbs-springboot.sql 导入数据库
- 浏览器 http://localhost:8080/
- 默认帐户 tomoya 123123
