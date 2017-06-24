## jar包运行方式

将代码clone下来，先修改配置文件 `src/main/resources/application.yml` 然后运行命令 `mvn clean package -Dmaven.test.skip=true` 

这个过程会下载很多jar包，比较慢，耐心等待，结束了，会出现 `[INFO] BUILD SUCCESS` 这时在target 文件夹下就可以找到 pybbs.jar 文件了，运行 `java -jar pybbs.jar` 就可以启动服务了

## 后台运行及日志查看

```
nohup java -jar pybbs-2.4.jar &
```

日志会默认存储在当前目录的nohup.out文件里，使用

```
tail -200f nohup.out
```

即可查看
