# OpenTask 前端部署步骤

## 一、阿里云CentOS 7.6全新部署

## 1. 安装Node.js和yarn

参考<https://github.com/nodesource/distributions/blob/master/README.md#installation-instructions-1>

安装10.x
```bash
curl -sL https://rpm.nodesource.com/setup_10.x | bash -
```

成功后有如下提示
```
## Run `sudo yum install -y nodejs` to install Node.js 10.x and npm.
## You may also need development tools to build native addons:
     sudo yum install gcc-c++ make
## To install the Yarn package manager, run:
     curl -sL https://dl.yarnpkg.com/rpm/yarn.repo | sudo tee /etc/yum.repos.d/yarn.repo
     sudo yum install yarn
```
按提示安装nodejs和yarn即可。gcc-c++ make也要安装。

## 2. build

按README操作即可

```bash
yarn install
yarn run build
```
`build`后生成的静态文件存放在`dist`。

```bash
mkdir -p /opt/opentask /opt/log/opentask
cp -rf dist/* /opt/opentask
```

## 3. 部署nginx
```bash
yum install -y nginx
systemctl start nginx
```
编辑配置文件`/etc/nginx/conf.d/opentask.conf`。

```
    upstream engine {
        server localhost:8080;
    }

    server {
        listen       80;
        server_name  39.100.36.238 opentask.chainpower.io;
        error_log    /opt/log/opentask/error.log;
        access_log   /opt/log/opentask/access.log  main;

        location / {
            root         /opt/opentask;
            index  index.html;
            try_files $uri $uri/ /index.html;
        }
        location /v1 {
            proxy_pass http://engine;
        }

        error_page 404 /404.html;
            location = /40x.html {
        }

        error_page 500 502 503 504 /50x.html;
            location = /50x.html {
        }
    }
```
更多配置可参考<https://cli.vuejs.org/guide/deployment.html#docker-nginx>

## 二、阿里云Ubuntu 18.04 LTS全新部署

### 1. 安装NodeJs和yarn
```bash
# Using Ubuntu
curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
sudo apt-get install -y nodejs
```
成功后输出如下提示
```
## Run `sudo apt-get install -y nodejs` to install Node.js 10.x and npm
## You may also need development tools to build native addons:
     sudo apt-get install gcc g++ make
## To install the Yarn package manager, run:
     curl -sL https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
     echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
     sudo apt-get update && sudo apt-get install yarn
```
按步骤安装yarn

## 2. build

按README操作即可

```bash
yarn install
yarn run build
```
`build`后生成的静态文件存放在`dist`。

```bash
mkdir -p /opt/opentask /opt/log/opentask
cp -rf dist/* /opt/opentask
```

## 3. 部署nginx
```bash
apt install -y nginx
```
安装完以后nginx会注册服务并自动启动，可以检查下启动是否成功
```bash
service nginx status
```

编辑配置文件`/etc/nginx/conf.d/opentask.conf`。

```
    upstream engine {
        server localhost:8080;
    }

    server {
        listen       80;
        server_name  39.100.36.238 opentask.chainpower.io;
        error_log    /opt/log/opentask/error.log;
        access_log   /opt/log/opentask/access.log  main;

        location / {
            root         /opt/opentask;
            index  index.html;
            try_files $uri $uri/ /index.html;
        }
        location /v1 {
            proxy_pass http://engine;
        }

        error_page 404 /404.html;
            location = /40x.html {
        }

        error_page 500 502 503 504 /50x.html;
            location = /50x.html {
        }
    }
```
更多配置可参考<https://cli.vuejs.org/guide/deployment.html#docker-nginx>
