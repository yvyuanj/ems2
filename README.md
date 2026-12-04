# 企业员工管理系统（EMS / HRMS）

基于 **Django 4.2 + MySQL 8.0** 的企业员工管理系统，覆盖部门、员工、管理员、考勤、薪资、公告、任务、数据可视化及 AI 对话助手等模块。

## 技术栈

- 后端：Django 4.2、PyMySQL
- 数据库：MySQL 8.0
- 前端：Bootstrap 3、jQuery 3.6、ECharts
- 图片处理：Pillow

## 功能模块

| 模块 | 说明 |
|---|---|
| 部门管理 | 部门的增删改查 |
| 员工管理 | 员工档案维护（姓名、年龄、账户、入职时间、手机号、头像、所属部门） |
| 管理员管理 | 后台账号维护、密码重置（仅超级管理员） |
| 登录 / 注销 | 手写 Session 登录校验，中间件做 RBAC 权限控制 |
| 任务管理 | AJAX 异步提交任务 |
| 考勤管理 | 员工考勤记录与状态统计 |
| 薪资管理 | 基本工资、奖金、扣款与实发工资核算 |
| 公告中心 | 公告发布与置顶 |
| 数据仪表盘 | ECharts 展示部门人数、薪资趋势、考勤状态等 |
| AI 对话助手 | 独立对话页面 + 全局悬浮球，当前为离线 Mock 回复，预留大模型接入位 |

## 环境要求

- Python 3.x
- MySQL 8.0
- 依赖见 `requirements.txt`

## 快速启动

1. 创建数据库（字符集 utf8mb4）：

   ```sql
   CREATE DATABASE ems2 DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
   ```

2. 修改 `ems/settings.py` 中的数据库连接信息（账号、密码、地址、端口）。

3. 执行数据库迁移，生成数据表：

   ```powershell
   python manage.py migrate
   ```

4. 启动开发服务器：

   ```powershell
   python manage.py runserver
   ```

5. 浏览器访问：`http://127.0.0.1:8000/login/`

## 默认账号

| 类型 | 用户名 | 密码 |
|---|---|---|
| 业务系统 | `admin` | `123456` |
| Django 后台 | `admin` | `Admin@123456` |

> 说明：业务账号密码在数据库中以 MD5 摘要存储；Django 后台账号为独立体系。

## 目录结构

```
ems2/
├── app01/                  # 业务应用
│   ├── models.py           # 数据模型
│   ├── forms.py            # 表单校验
│   ├── middleware.py        # 登录校验 + RBAC 权限中间件
│   ├── utils/               # 分页、Bootstrap 辅助
│   └── views/               # 各模块视图（account/admin/depart/user/...）
├── ems/                    # 项目配置
│   ├── settings.py         # 全局配置（数据库、中间件、日志等）
│   └── urls.py             # 全局路由
├── templates/              # 页面模板
├── static/                 # 静态资源（CSS、JS、插件）
├── manage.py               # Django 命令入口
└── requirements.txt        # Python 依赖
```

## 备注

- `settings.py` 中数据库密码为本地开发明文，上线前建议改为环境变量读取。
- AI 对话模块当前使用离线 Mock 回复；接入真实大模型时，替换 `app01/views/ai.py` 中的回复逻辑即可，前端与路由无需改动。
