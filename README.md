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
