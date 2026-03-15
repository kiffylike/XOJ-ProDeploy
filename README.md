# XOJ-ProDeploy
🚀 XOJ Pro
XOJ Pro 是一款基于 QDUOJ 二次开发的开源在线评测系统（Online Judge）。本项目旨在通过 UI 深度定制、功能精简与性能优化，为算法爱好者提供一个更加纯粹、流畅的刷题平台。

✨ 核心特性
极致视觉体验：针对原版 UI 进行重构，采用更加现代化的配色方案与响应式布局。

架构精简：剔除冗余模块，保留最核心的判题逻辑，确保系统运行轻量化。

Docker 一键部署：基于容器化技术，只需一行命令即可在任何环境完成部署。

多语言支持：完美支持 C, C++, Java, Python, Go 等多种主流编程语言。

🛠️ 快速部署
在开始之前，请确保您的系统已安装 Docker 和 Docker Compose。

Bash
# 1. 克隆部署仓库
git clone https://github.com/kiffylike/XOJ-ProDeploy.git && cd XOJ-ProDeploy

# 2. 启动服务
docker compose -f docker-compose.xoj-pro.yml up -d
启动完成后，访问 http://localhost 即可看到您的 XOJ Pro 实例。

🏗️ 技术栈
Frontend: Vue.js / Element-UI

Backend: Python (Django)

Judge Server: Go (Sandboxed execution)

Database: PostgreSQL & Redis

Infrastructure: Docker / Nginx

📜 致谢与许可
感谢 Qingdao University 开发的 OnlineJudge 为本项目提供坚实的基础。

本项目遵循 MIT License 开源协议。

🌟 开发者札记 (Maintainer's Note)
"一生只做一件事，把这件事做到极致。" —— 蔡志忠

XOJ Pro 的诞生源于对纯粹技术的追求。我希望通过这个项目，不仅能磨练自己的工程实践能力，也能为开源社区贡献一份微薄的力量。

如果你喜欢这个项目，欢迎给一个 Star ⭐ 以示鼓励！
