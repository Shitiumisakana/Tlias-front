# Tlias 教学管理系统 - 前端 (Tlias-front)

本项目是 **Tlias 教学管理系统** 的配套前端工程。基于 Nginx 托管，适配 Nacos + Spring Cloud 微服务架构，为学生管理、课程选课等功能提供高效、响应式的交互界面。

## 🛠️ 技术栈

* **核心框架**: Vue.js
* **UI 组件库**: Element Plus
* **网络请求**: Axios
* **构建工具**: Vite / Webpack
* **容器/代理**: **Nginx** (用于静态资源托管与反向代理)

---

## 📂 项目结构

Plaintext

```
Tlias-nginx
├── conf/               # Nginx 配置文件 (nginx.conf)
├── html/               # 编译后的静态页面资源 (Vue Dist)
├── logs/               # Nginx 运行日志
└── README.md           # 项目说明文档
```

---

## 🚀 快速开始

### 1\. 环境准备

* 确保本地已安装 **Nginx**。
* 确保后端微服务集群（Gateway, Auth, Student 等）已启动，特别是 **Spring Cloud Gateway** (默认端口: `9527`)。

### 2\. 本地部署

1. **代码存放**：将本项目内容解压至 Nginx 运行目录，或在配置文件中指定路径。
2. **配置 Nginx**：编辑 `conf/nginx.conf`，确保包含以下逻辑：

* **静态资源**：`root` 指向项目下的 `html` 目录。
* **反向代理**：配置 `location /api/` 转发至后端网关。

Nginx

```
upstream tlias_gateway {
    server 127.0.0.1:9527; # 指向 Spring Cloud Gateway
}
server {
    listen       80;
    server_name  localhost;
    # 前端静态资源
    location / {
        root   html;
        index  index.html index.htm;
        try_files $uri $uri/ /index.html; # 解决 Vue Router 刷新 404
    }
    # 反向代理后端 API
    location /api/ {
        proxy_pass http://tlias_gateway/;
    }
}
```

1. **启动服务**：

Bash

```
# 启动 Nginx
start nginx
# 或者重新加载配置
nginx -s reload
```

### 3\. 访问

打开浏览器访问：`http://localhost:80`（根据自己的配置）

---

## 🔗 相关仓库

* **后端仓库**: [Tlias-Teaching-Management-System](https://www.google.com/search?q=%23)

---

**Note**: 本项目主要作为微服务架构下的前端展现层，建议配合 Nacos 控制台监控服务状态。
