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
按提示安装nodejs和yarn即可。gcc-c++ make可以不安装。

## 2. 按README操作即可

```bash
yarn install
yarn run build
```
`build`后生成的静态文件存放在`dist`。