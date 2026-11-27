# basicphoto — 图片标注练习（学习档案）

手写的前后端练习项目，**已停止维护**，仅作学习轨迹存档。

- **后端** `photo-api/`：Express + Prisma（PostgreSQL），提供图片静态服务、标注（矩形框坐标）与用户标签 CRUD，含两次 schema migration。
- **前端** `photo-tagging/`：React + Vite + Axios，实现图片浏览、框选标注与标签管理界面。
- **状态**：代码可运行（需自备 PostgreSQL 与环境变量），无测试与部署配置。
