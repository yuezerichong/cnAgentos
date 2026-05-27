# 智慧数据洞察系统

## 项目简介

本系统是一个基于 Python Tornado 框架开发的 B/S 结构 Web 应用，采用 MVC 设计模式构建。项目定位为**智慧数据洞察系统**，目前已完成用户认证模块和基础框架搭建，未来将逐步实现数据分析、可视化展示等高级功能。

---

## 技术选型

### 后端技术栈

| 分类 | 技术方案 | 版本信息 |
|------|---------|---------|
| 开发语言 | Python | 3.12.x |
| Web 框架 | Tornado | 6.5.5 |
| 数据存储 | SQLite3 | 轻量级内置数据库 |

### 前端技术栈

| 分类 | 技术方案 | 备注说明 |
|------|---------|---------|
| 模板引擎 | Tornado Template | 服务端渲染 |
| UI 组件库 | Layui | 2.13.6（本地部署） |
| 样式框架 | Bootstrap | 5.3.8（本地部署） |
| 图标系统 | FontAwesome | 5.15.4（本地部署） |
| 样式语言 | CSS3 | 自定义样式 |
| 交互脚本 | JavaScript | 前端交互逻辑 |

### 其他工具

| 分类 | 技术方案 |
|------|---------|
| 环境管理 | venv |

### 本地资源路径

所有前端资源均已本地化，保存在 `app/static/dist/` 目录：

- **Layui**：`app/static/dist/layui-v2.13.6/layui/`
  - 样式：`layui.css`
  - 脚本：`layui.js`
  - 字体：`font/` 目录

- **Bootstrap**：`app/static/dist/bootstrap-5.3.8-dist/`
  - 样式：`css/bootstrap.min.css`
  - 脚本：`js/bootstrap.bundle.min.js`

- **FontAwesome**：`app/static/dist/fontawesome-free-5.15.4-web/`
  - 样式：`css/all.min.css`
  - 字体：`webfonts/` 目录

> 提示：后续开发必须使用本地资源，禁止引入外部 CDN。

---

## 项目结构

```
cnAgentos/
├── app.md                          # 项目结构说明文档
├── app.py                          # Tornado 服务入口
├── README.md                       # 项目说明文档
├── text.py                         # 临时脚本（初始化管理员账号）
├── venv/                           # Python 虚拟环境
├── database/                       # 数据库目录
│   └── app.db                      # SQLite 数据库文件
└── app/                            # 应用主包
    ├── __init__.py                 # 包初始化
    ├── controllers/                # 控制器层
    │   ├── __init__.py
    │   ├── base.py                 # 基础控制器
    │   ├── auth.py                 # 认证控制器
    │   └── home.py                 # 首页控制器
    ├── models/                     # 模型层
    │   ├── __init__.py
    │   ├── db.py                   # 数据库模型
    │   └── user.py                 # 用户模型
    ├── static/                     # 静态资源
    │   ├── css/
    │   │   └── base.css
    │   └── js/
    │       └── base.js
    └── templates/                  # 模板文件
        ├── base.html               # 基础模板
        ├── login.html              # 登录页
        ├── index.html              # 首页
        └── register.html           # 注册页
```

---

## 系统架构

### MVC 三层设计

系统严格遵循 MVC 架构模式：

#### 1. Model 层 - `app/models/`

负责数据处理、业务逻辑和数据库交互。

- **`db.py`** - 数据库基础设施
  - `_project_root()` - 获取项目根目录
  - `DB_PATH` - 数据库文件路径
  - `get_connection()` - 获取数据库连接
  - `init_db()` - 初始化数据表

- **`user.py`** - 用户模型
  - `_hash_password(password, salt)` - PBKDF2-HMAC-SHA256 密码加密
  - `UserRepository.create_user()` - 创建用户
  - `UserRepository.get_user_by_username()` - 根据用户名查询
  - `UserRepository.verify_user()` - 验证用户身份

#### 2. View 层 - `app/templates/` + `app/static/`

负责界面展示和前端交互。

- **模板继承**：`base.html` 作为父模板，其他页面继承
- **模板语法**：使用 Tornado 模板引擎
- **静态资源**：通过 `static_url()` 引用，支持版本控制

#### 3. Controller 层 - `app/controllers/`

负责接收请求、处理业务、返回响应。

- **`base.py`** - 基础控制器
  - `BaseHandler.get_current_user()` - 统一登录状态管理

- **`auth.py`** - 认证控制器
  - `LoginHandler` - 登录处理
  - `LogoutHandler` - 登出处理

- **`home.py`** - 首页控制器
  - `IndexHandler` - 首页展示

---

## 已实现功能

### 1. 用户认证系统

- **登录界面**：`/auth/login`
  - 支持 GET 展示、POST 提交
  - 用户名、密码输入
  - XSRF 防护
  - 表单验证和错误提示

- **密码验证流程**：
  ```
  用户提交 → LoginHandler.post() → UserRepository.verify_user() 
  → 查询用户 → 密码比对 → 设置安全 Cookie → 跳转首页
  ```

- **安全 Cookie**：
  - 使用 `set_secure_cookie()` 保存状态
  - Cookie 签名密钥：`demo-cookie-secret-change-me`

### 2. 登录状态检查

- **统一认证机制**：
  - 需登录的 Handler 继承 `BaseHandler`
  - 重写 `get_current_user()` 读取 Cookie
  - 配合 `@tornado.web.authenticated` 装饰器

### 3. 用户退出

- **退出接口**：`/auth/logout`
  - POST 请求清除 Cookie
  - 跳转登录页面

### 4. 数据库初始化

- **自动建表**：服务启动时调用 `init_db()` 创建 `users` 表
- **表结构**：
  ```sql
  CREATE TABLE IF NOT EXISTS users(
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      username TEXT NOT NULL UNIQUE,
      password_hash TEXT NOT NULL,
      salt TEXT NOT NULL,
      create_at TEXT NOT NULL DEFAULT(datetime('now'))
  );
  ```

### 5. 测试账号创建

- **临时脚本**：`text.py`
  - 调用 `UserRepository.create_user("admin", "123456")`
  - 密码使用 PBKDF2 加密存储

---

## URL 路由配置

| 路由 | 处理函数 | 功能说明 | 认证要求 |
|------|---------|---------|---------|
| `/` | `IndexHandler.get()` | 系统首页 | 已登录 |
| `/auth/login` | `LoginHandler.get()` / `LoginHandler.post()` | 登录页 | 无 |
| `/auth/logout` | `LogoutHandler.post()` | 退出登录 | 已登录 |

---

## 安全设计

### 1. XSRF 防护

- 全局开启：`xsrf_cookies=True`
- 表单内置 token：`{% module xsrf_form_html() %}`
- Tornado 自动校验 POST 请求

### 2. 密码安全

- **算法**：PBKDF2-HMAC-SHA256
- **迭代次数**：100,000 次
- **盐值**：16 字节随机盐
- **存储**：哈希 + 盐值分离存储

### 3. 安全 Cookie

- 使用 `set_secure_cookie()`
- Cookie 内容签名防篡改
- 密钥：`cookie_secret="demo-cookie-secret-change-me"`

### 4. SQL 注入防护

- 所有查询使用参数化语句
- 示例：`conn.execute("SELECT ... WHERE username = ?", (username,))`

---

## 环境搭建指南

### 1. 创建虚拟环境

```bash
python -m venv venv
```

### 2. 激活虚拟环境

**Windows PowerShell：**
```powershell
.\venv\Scripts\Activate.ps1
```

**Windows CMD：**
```cmd
.\venv\Scripts\activate.bat
```

### 3. 安装依赖

```bash
pip install tornado==6.5.5
```

### 4. 启动服务

```bash
python app.py
```

服务默认端口：**10086**

访问地址：`http://127.0.0.1:10086/auth/login`

### 5. 创建测试账号（首次运行）

```bash
python text.py
```

---

## Tornado 核心特性

### 1. Application 配置

```python
settings = dict(
    template_path = os.path.join(base_url, "app", "templates"),
    static_path = os.path.join(base_url, "app", "static"),
    cookie_secret = "demo-cookie-secret-change-me",
    login_url = "/auth/login",
    xsrf_cookies = True,
    debug = True,
    autoreload = True
)
```

### 2. 路由注册

```python
tornado.web.Application([
    (r"/", IndexHandler),
    (r"/auth/login", LoginHandler),
    (r"/auth/logout", LogoutHandler)
], **settings)
```

### 3. 多进程部署

```python
server = HTTPServer(app)
server.bind(10086)
server.start()
```

### 4. 事件循环

```python
tornado.ioloop.IOLoop.current().start()
```

---

## 数据库设计

### 当前数据表

**users 表** - 用户信息表

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | INTEGER | PRIMARY KEY AUTOINCREMENT | 用户 ID |
| username | TEXT | NOT NULL UNIQUE | 用户名 |
| password_hash | TEXT | NOT NULL | 密码哈希 |
| salt | TEXT | NOT NULL | 密码盐值 |
| create_at | TEXT | DEFAULT(datetime('now')) | 创建时间 |

### 未来扩展建议

根据系统需求，可能需要新增：

- `analysis_tasks` - 分析任务表
- `data_sources` - 数据源配置表
- `query_records` - 查询记录表
- `user_settings` - 用户设置表
- `chat_messages` - 消息记录表

---

## 模板系统

### 模板继承

所有页面继承 `base.html`，通过 `{% block body %}{% end %}` 注入内容。

**base.html 结构：**
```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{{ title }}</title>
    <link rel="stylesheet" href="{{ static_url('css/base.css') }}">
    <script src="{{ static_url('js/base.js') }}"></script>
</head>
<body>
    <div class="container">
        {% block body %}{% end %}
    </div>
</body>
</html>
```

### 变量传递

Controller 中通过 `self.render()` 传递变量：

```python
self.render("login.html", title="登录", error=None)
self.render("index.html", title="首页", username=self.current_user)
```

---

## 编码规范

### 1. 命名规则

- 文件名：蛇形命名，如 `base.py`、`user.py`
- 类名：大驼峰命名，如 `BaseHandler`、`UserRepository`
- 方法名：蛇形命名，如 `get_current_user()`、`verify_user()`
- 私有方法：单下划线前缀

### 2. 类型注解

Model 层使用类型注解：
```python
def create_user(username: str, password: str) -> bool:
def get_user_by_username(username: str) -> dict | None:
```

### 3. 文档字符串

关键方法包含说明：
```python
"""
创建新用户
:param username: 用户名
:param password: 密码
:return: 成功返回 True，重复返回 False
"""
```

### 4. 异常处理

使用 try-except 捕获异常：
```python
try:
    with get_connection() as conn:
        conn.execute("INSERT ...", (...))
    return True
except sqlite3.IntegrityError:
    return False
```

---

## 待完善项

### 1. 功能开发

- [ ] 注册功能
- [ ] 密码重置/修改
- [ ] 角色权限管理
- [ ] 会话超时
- [ ] 记住登录状态

### 2. 安全加固

- [ ] Cookie 密钥从配置读取
- [ ] 密码强度校验
- [ ] 登录失败限制
- [ ] HTTPS 支持
- [ ] XSRF token 刷新

### 3. 代码优化

- [ ] register.html 模板
- [ ] base.js 脚本
- [ ] 配置文件分离
- [ ] 日志系统
- [ ] 错误页面定制

### 4. 测试覆盖

- [ ] 单元测试
- [ ] 接口测试
- [ ] UI 测试

---

## 未来规划

### 第一阶段：基础完善

1. 完善注册/密码修改
2. 用户信息管理
3. 系统设置
4. 日志记录

### 第二阶段：数据洞察

1. 分析任务配置
2. 数据源管理
3. 监控规则配置
4. 告警通知
5. 报告生成

### 第三阶段：智能查询

1. 自然语言查询
2. 语义解析
3. 结果可视化
4. 查询历史
5. 常用模板

### 第四阶段：系统优化

1. 多数据源支持
2. 缓存机制
3. 性能优化
4. 权限细粒度控制
5. 数据导出

---

## 常见问题

### Q1: 如何修改服务端口？

修改 `app.py` 中的 `server.bind(10086)` 即可。

### Q2: 如何重置管理员密码？

删除 `database/app.db`，重启服务后运行 `python text.py`。

### Q3: 如何关闭调试模式？

修改 `app.py` 中的 `debug=True` 为 `debug=False`，并关闭 `autoreload=True`。

### Q4: 数据库文件在哪里？

位于 `database/app.db`，由 `init_db()` 自动创建。

---

## 版本记录

| 版本 | 日期 | 说明 |
|------|------|------|
| v0.1.0 | 2026-05-28 | 初始版本，完成框架和登录功能 |

---

## 参考资料

- [Tornado 官方文档](https://www.tornadoweb.org/)
- [Tornado 模板语法](https://www.tornadoweb.org/en/stable/template.html)
- [SQLite3 Python API](https://docs.python.org/3/library/sqlite3.html)
- [PBKDF2 密码加密](https://docs.python.org/3/library/hashlib.html#hashlib.pbkdf2_hmac)

