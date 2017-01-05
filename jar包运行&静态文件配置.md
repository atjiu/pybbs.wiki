## jar包运行方式

将代码clone下来，先修改配置文件 `src/main/resources/application.yml` 然后运行命令 `mvn clean package -Dmaven.test.skip=true` 

这个过程会下载很多jar包，比较慢，耐心等待，结束了，会出现 `[INFO] BUILD SUCCESS` 这时在target 文件夹下就可以找到 pybbs-2.4.jar 文件了，运行 `java -jar pybbs-2.4.jar` 就可以启动服务了

## 静态资源文件映射

两种方式，可以使用nodejs的一个工具 [http-server](https://www.npmjs.com/package/http-server)，这个需要电脑上装有nodejs环境，然后按照人家的介绍安装即可

第二种方式是用nginx（推荐）下面贴一下nginx里的配置，大家看一下就明白了

```
server {
  listen       80;
  server_name  bbs.tomoya.cn;
  location / {
    proxy_pass   http://127.0.0.1:4000/;
    include conf.d/proxy.conf;
  }
  location ~ \.(mp4|jpg|jpeg|gif|png|bmp|js|css|ico|ttf|apk|woff|svg)$ {
    access_log /var/log/nginx/bbs_static.log;
    root '/home/static/bbs';
    expires 7d;
  }
  error_page   500 502 503 504  /50x.html;
  location = /50x.html {
    root   /usr/share/nginx/html;
  }
}
```

## 后台运行及日志查看

```
nohup java -jar pybbs-2.4.jar &
```

日志会默认存储在当前目录的nohup.out文件里，使用

```
tail -200f nohup.out
```

即可查看
