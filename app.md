# 项目目录说明

## 根目录文件
- `app.md`：本文件，用于说明项目结构，帮助理解项目组织
- `app.py`：程序主入口，基于 Tornado 框架，采用 MVC 架构
- `test.py`：测试脚本，用于模块测试，可写临时测试用例

---

## 主应用包：`app/`
项目的核心业务包

- `__init__.py`：Python 包标识文件

### `app/controllers/`（MVC 控制层）
- `auth.py`：认证相关控制器，包括登录、注册、退出功能
- `base.py`：控制器基类，提供统一的登录状态获取
- `home.py`：首页控制器逻辑
- `__init__.py`：模块初始化文件
- `__pycache__/`：Python 字节码缓存目录

### `app/models/`（业务数据模型层）
- `db.py`：SQLite 数据库访问模型，可扩展支持 MySQL/PostgreSQL
- `user.py`：用户相关业务模型
- `__init__.py`：模块初始化文件
- `__pycache__/`：Python 字节码缓存目录

### `app/static/`（视图层静态资源）
- `css/`（样式目录）
  - `base.css`：公共基础样式
- `js/`（脚本目录）
  - `base.js`：公共基础脚本

### `app/templates/`（视图层模板）
- `base.html`：公共基础模板
- `index.html`：系统首页模板
- `login.html`：登录页面模板
- `register.html`：注册页面模板
- `__pycache__/`：Python 字节码缓存目录

---

## `database/`（数据存储目录）
用于存放 SQLite 数据库文件或 SQL 脚本
- `app.db`：当前使用的 SQLite 数据库，由 `init_db()` 在启动时自动检查创建

---

## `venv/`（Python 虚拟环境）
基于 Python 3.12 创建的虚拟环境
- 创建命令：`python -m venv venv`
- 后续开发和运行需在该虚拟环境中进行
