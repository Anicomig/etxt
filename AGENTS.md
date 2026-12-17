# AGENTS.md

> 本文件是 `etxt` 项目的 agent 工作说明。被 DSH（`@deepseek-ai/dsh-agent-instructions`）自动加载为项目指令链。
> 适用范围：本仓库根目录及其所有子目录。

---

## 项目是什么

`etxt` 是一个 **Windows 加密文本工具**。把 `.txt` / `.md` 转成双击需要密码的 `.etxt` 文件。

核心工作流：**双击 → 输密码 → 在内置暗色编辑器里改 → 关闭时自动加密回写**。

**明文从不落盘**：解密后的内容只存在于内存中的编辑控件里，不写任何临时文件、不调用外部编辑器。

技术栈：Python 3.14 + `cryptography`（AES-256-GCM + scrypt）+ `tkinter` + `Pillow` + PyInstaller（onedir）。

---

## 目录结构

```
etxt/                     仓库根（= 项目根，由 .git 标记）
├── etxt/                 Python 包，与项目同名
│   ├── crypto.py         加密格式：信封加密 + 恢复码
│   ├── master.py         通用密码与恢复码保管
│   ├── store.py          原子写回 + 会话口令缓存
│   ├── settings.py       窗口状态持久化
│   ├── authdialog.py     统一认证对话框
│   ├── savedlg.py        保存位置选择
│   ├── ui.py             编辑器与控件（暗色主题，最大文件 1837 行）
│   ├── app.py            主流程编排
│   ├── assoc.py          注册表：文件关联 + 右键菜单 + 新建菜单
│   ├── selftest.py       环境自检
│   └── __main__.py       命令行入口
├── tests/                pytest，153 个测试
├── tools/                生成脚本与演示脚本
│   ├── gen_icon.py       图标生成器
│   ├── switch_icon.py    图标主题切换
│   ├── demo_*.py         各界面演示
│   └── icon/             图标辅助脚本
├── assets/               图标成品（.ico / .png）
├── docs/                 调研与设计文档
├── run_etxt.pyw          源码启动器
├── etxt.spec             PyInstaller 配置
└── pytest.ini
```

---

## 环境

```bat
:: Python 解释器（本机）
set PY=C:\Users\Anicomig\AppData\Local\Python\pythoncore-3.14-64\python.exe

:: 跑测试
%PY% -m pytest . -q

:: 打包
%PY% -m PyInstaller --noconfirm --clean etxt.spec --distpath dist --workpath build
```

依赖：`pip install cryptography pillow pytest pyinstaller`

---

## 常用命令

```bat
:: 新建加密文件（走完整流程）
%PY% run_etxt.pyw

:: 加密现有文件
%PY% run_etxt.pyw --encrypt <文件…>

:: 生成图标
%PY% tools\gen_icon.py

:: 切换图标主题（dark / light / status）
%PY% tools\switch_icon.py dark
```

**命令行入口**（打包后为 `etxt.exe`）：

| 参数 | 作用 |
|---|---|
| `--install` | 注册文件关联与右键菜单 |
| `--uninstall` | 移除全部注册表项 |
| `--status` | 检查关联健康度 |
| `--selftest` | 环境自检（写 `%APPDATA%\etxt\selftest.log`） |
| `--new [路径]` | 新建加密文件 |
| `--shell-new <路径>` | 供右键「新建」调用 |
| `--encrypt <文件…>` | 加密普通文本，支持多文件 |
| `--change <文件.etxt>` | 修改密码 |

---

## 代码约定

### 纯逻辑与 UI 分离

`crypto.py` / `store.py` / `settings.py` / `master.py` **不得导入 tkinter**。这四个模块必须能脱离 GUI 单测，这是测试套件的基础。

### 原子写

所有落盘走 `store.atomic_write`（临时文件 + `os.replace`）。**不要直接 `open(path, "w")` 写用户文件**——断电会留下半截密文。

### 注册表只碰 HKCU

只用 `HKCU\Software\Classes\...`，**不碰 HKLM、不申请管理员权限**。

### 失败要显式

宁可弹错误框，也不要静默产出坏文件。加密失败、写入失败、路径非法都要有明确的用户可见反馈。

### 路径处理

用 `os.path.abspath`，**不要用 `Path.resolve()`**——Windows 上 `resolve()` 会做盘符映射，可能把 `F:\` 改写成别的路径，导致关联指向不存在的文件。

### 密码与密钥

- 通用密码与恢复码只以**密文**形式存进 `%APPDATA%\etxt\master.json`，绝不落明文。
- `master.json`、`settings.json`、`*.etxt` **已被 `.gitignore` 排除**，任何时候都不要把它们加入版本控制。

---

## 加密格式要点

`ETXT2` 格式，信封头固定 176 字节：

```
偏移    长度    内容
0       6       magic "ETXT2\0"
6       1       version = 2
7       1       flags (bit0 = 含恢复码)
8       16      salt_pw      密码派生盐
24      16      salt_rc      恢复码派生盐
40      12      nonce_body   正文 GCM nonce
52      12      nonce_wrap_pw
64      12      nonce_wrap_rc
76      4       body_len
80      48      wrapped_pw   被密码密钥封装的 DEK
128     48      wrapped_rc   被恢复码密钥封装的 DEK
176     N       body         正文密文
```

**信封加密不变量**：

- 随机主密钥 DEK（32 字节）加密正文
- DEK 分别用「密码派生密钥」和「恢复码派生密钥」各封装一份
- **改密码只重写信封头，不重加密正文**
- **编辑保存必须保留恢复通道**：只替换正文密文段，信封头原样保留。若重新用 `crypto.encrypt()` 整体重建，恢复块会变成全 0，用户抄下的恢复码随即失效

scrypt 参数：`n=2¹⁵, r=8, p=1`（本机实测约 82 ms/次），这是「可接受延迟 / 足够昂贵」的平衡点。

---

## 测试

```bat
%PY% -m pytest . -q
```

当前 **153 passed**。测试分布：

| 文件 | 数量 | 覆盖 |
|---|---|---|
| `test_crypto.py` | 32 | 加密格式、往返、篡改检测 |
| `test_authflow.py` | 23 | 认证流程、加密调用链 |
| `test_master.py` | 23 | 通用凭据、独立密码、恢复码回归 |
| `test_savedlg.py` | 17 | 保存对话框、文件名冲突 |
| `test_assoc.py` | 15 | 注册表关联、右键菜单、新建菜单 |
| `test_settings.py` | 12 | 配置持久化 |
| `test_store.py` | 11 | 原子写、会话缓存 |
| `test_dialog_layout.py` | 8 | 长文本自适应、恢复码展示策略 |
| `test_roundtrip.py` | 8 | 端到端往返 |
| `test_focus.py` | 4 | 窗口焦点 |

### 测试注意

`tests/test_assoc.py` 的 `clean_assoc` fixture 会**写真实注册表**（HKCU），teardown 时恢复到打包版 exe。改这个 fixture 时务必带上自定义图标参数，否则跑完测试图标会退回 exe 内嵌图标。

---

## 部署与验证

### 部署位置

| 用途 | 路径 |
|---|---|
| 程序 | `%LOCALAPPDATA%\etxt-app\` |
| 配置与密钥 | `%APPDATA%\etxt\` |

`Local` 放可重建的机器本地数据，`Roaming` 放用户数据。

**改了源码必须重新部署并重装关联**：

```powershell
Copy-Item dist\etxt\etxt.exe "$env:LOCALAPPDATA\etxt-app\" -Force
Copy-Item dist\etxt\_internal "$env:LOCALAPPDATA\etxt-app\_internal" -Recurse -Force
python -c "from etxt import assoc; assoc.install(r'C:\Users\Anicomig\AppData\Local\etxt-app\etxt.exe', r'C:\Users\Anicomig\AppData\Local\etxt-app\etxt-dark.ico')"
```

### 验证要求

**不要只跑程序化测试就宣称完成。** 用户明确要求真实证据：

- 图标改动 → 真实截图对比系统 `.txt` 图标
- 注册表改动 → `check_health()` + 读注册表实际值
- 新建菜单 → 真实右键截图，确认菜单项出现
- 打包改动 → 解压 zip 后跑 `--selftest`

### 图标

图标是纯注册表项（`DefaultIcon`），**与文件内容和密钥无关**，改图标不会影响任何加密文件。

Windows 文件图标**不支持按主题自动切换**（注册表只能指向一个 .ico），需手动：

```bat
%PY% tools\switch_icon.py dark     :: 灰 224
%PY% tools\switch_icon.py light    :: 灰 208
```

---

## 已知的坑

这些是实测踩过的，不要重新踩一遍：

| 坑 | 现象 | 原因 |
|---|---|---|
| 系统记事本泄漏明文 | `TabState\*.bin` 能翻到内容 | 记事本持久化未保存的编辑状态 |
| Typora 泄漏明文 | `draftsRecover\` 有明文快照 | 同上 |
| `.md` 右键菜单不生效 | 菜单里没有 | `.md` 的 ProgId 是 `JeffBox.Markdown` 不是 `txtfile`，要用 `SystemFileAssociations` |
| ShellNew 不出现 | 新建菜单里没有该项 | `ShellNew` 必须挂**扩展名键**下（`.etxt\ShellNew`），不是 ProgId 下 |
| ShellNew 生成坏文件 | 双击报「文件损坏」 | `NullFile` 会建 0 字节文件；`.etxt` 是加密格式，0 字节不合法。要用 `Command` 让程序接管 |
| 图标在深色主题不可见 | 图标像消失 | 近黑线条在 RGB(25,25,25) 背景上对比度为 1 |
| 图标偏小 | 比系统 `.txt` 小一圈 | 宽高约束算错，宽度被压到 68%；应同时约束宽高取小者 |
| 两个 StringVar 不同步 | 改名后按钮永久变灰 | 校验读的是另一个变量实例 |
| 长文本裁掉按钮 | 底部按钮显示不全 | 固定 `geometry` 不随内容长高，需 `trace_add` + `_grow_to_fit()` |
| `Path.resolve()` 改写路径 | 关联指向不存在的路径 | Windows 盘符映射，改用 `os.path.abspath` |
| onefile 在受限目录失败 | `Could not create temporary directory!` | 需解压到 TEMP，改用 onedir |
| pytest 污染真实关联 | 跑完测试后关联/图标被改 | fixture teardown 必须恢复打包版 exe + 显式传 icon 参数 |

---

## Git

- 分支：`main`，远程 `https://github.com/Anicomig/etxt.git`
- 仓库公开，MIT 许可
- `dist/`、`build/` 不入库
- `master.json`、`settings.json`、`*.etxt` 已被 `.gitignore` 排除，**提交前务必确认没有混入**

发布包（zip，排除密钥）包含：`etxt.exe` + `_internal/` + 两个 `.ico` + `install.bat` + `uninstall.bat` + `README.md` + `LICENSE`。
