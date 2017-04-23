## 快速开始

- 下载[releases](https://github.com/tomoya92/pybbs/releases/)里最新的jar包
- 运行 java -jar pybbs-xx.jar(要看jar包名称) 即可

## 自定义配置文件

将项目里的application.yml文件拷贝一份到jar包所在位置，修改里面的内容，然后启动服务(java -jar pybbs-xx.jar)即可

## 静态资源映射方法

下面用nginx做静态资源映射说明

1. 安装nginx
2. 配置nginx.conf文件，添加下面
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
3. 根据自己的环境更改一下root的值，配置一下地址即可
4. 启动的时候加上staticUrl，写上你的nginx里配置的地址