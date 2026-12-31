# Software_Test_Development_45Days

玥玥的 45 天软件测试开发（测开）系统实战项目。  
本项目严格按照**可迁移、零硬编码、无敏感信息、独立虚拟环境**标准组织，方便在两周后无缝迁移到个人 Windows 笔记本继续学习，最终沉淀为可直接写入简历并展示给面试官的自动化测试工程。

## 1. 环境要求

- 操作系统：Windows 10 / 11
- Python：推荐 3.10+（当前环境为 Python 3.13）
- Git：任意最新版本

## 2. 首次配置（及迁移到个人电脑后的配置步骤）

在项目根目录 `Software_Test_Development_45Days/` 打开 PowerShell，执行以下命令：

```powershell
# 1. 创建独立虚拟环境（不污染全局 Python）
python -m venv .venv

# 2. 激活虚拟环境（如果提示执行策略限制，可先运行 Set-ExecutionPolicy -Scope CurrentUser RemoteSigned）
.\.venv\Scripts\Activate.ps1

# 3. 升级 pip 并安装基础依赖
python -m pip install --upgrade pip
pip install -r requirements.txt

# 4. 第五阶段（第 28 天）开始 Playwright 时再安装浏览器内核
# playwright install chromium
```

## 3. 目录结构说明

```text
Software_Test_Development_45Days/
├── README.md                       # 项目总说明与环境迁移指南
├── requirements.txt                # Python 依赖清单
├── .gitignore                      # Git 忽略规则（排除 .venv、日志、密钥等）
├── 00_学习规划/                     # 知识地图、45天路线、每日进度、阶段复盘
├── 01_Python进阶/                   # 第 1-8 天：Python 测试编程基础
├── 02_requests接口自动化/           # 第 9-15 天：HTTP 与 requests 实战
├── 03_pytest测试框架/               # 第 16-22 天：pytest 框架与工程化
├── 04_数据驱动与Mock/               # 第 23-27 天：DDT 与 unittest.mock
├── 05_Playwright_UI自动化/          # 第 28-33 天：Playwright 与 POM
├── 06_性能测试与CI/                 # 第 34-38 天：Locust 性能测试与 GitHub Actions
├── 07_综合项目/                     # 第 39-45 天：可写进简历的综合自动化框架
└── 08_面试准备/                     # 按模块沉淀的测开高频面试题与复盘
```

每个学习阶段目录统一包含：
- `notes/`：每日学习笔记与代码点评复盘
- `exercises/`：独立编写的练习代码
- `mini_project/`：该阶段的小型实战成果

## 4. 两周后迁移到个人电脑清单

1. **不要复制 `.venv/`**（体积大且与本机 Python 路径绑定），在个人电脑上按第 2 节重新 `python -m venv .venv` + `pip install -r requirements.txt` 即可。
2. 推荐将整个 `Software_Test_Development_45Days/` 初始化为 Git 仓库并推送到个人私有/公开 GitHub 仓库，或直接打包拷贝该文件夹（不含 `.venv`）。
3. 严禁在代码中写入真实密码、Token、API Key，统一使用环境变量或本地 `.env` 文件（已在 `.gitignore` 中忽略）。
