# Tlias 教学管理系统 - 前端 (Tlias-front)

本项目是 Tlias 教学管理系统的配套前端工程。基于 Nacos + Spring Cloud 微服务架构构建的教务管理平台前端实现，提供了学生管理、课程选课等功能的高效交互界面。后端链接https://github.com/Shitiumisakana/Tlias

---

## 🛠️ 技术栈
* **容器/代理**: Nginx (用于静态资源托管与请求转发)
* **核心框架**: Vue.js
* **UI 组件库**: Element Plus
* **网络请求**: Axios
* **构建工具**: Webpack / Vite

---

## 📂 项目结构
```text
Tlias-nginx
├── html             # 静态页面资源
├── conf             # Nginx 配置文件 (nginx.conf)
├── logs             # 运行日志
└── README.md        # 项目说明文档

---

## 🚀 快速开始

### 1\. 环境准备

* 确保本地已安装 **Nginx**。
* 确保后端微服务（Gateway, Auth, Student 等）已启动并正常运行。

### 2\. 本地部署

1. 将本项目代码克隆或解压到你的 Nginx 运行目录下（或在 `nginx.conf` 中指定本目录路径）。
2. 修改 `conf/nginx.conf`：

* 配置 `upstream` 指向后端的 **Spring Cloud Gateway (默认 9527)**。
* 配置静态资源路径 `root` 为当前项目下的 `html` 目录。
3. 启动 Nginx 服务：

Bash

```
nginx.exe
```
