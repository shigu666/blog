---
title: 为 DSH 加上 Everything：让智能体快速搜索 Windows 文件
published: 2026-12-08
description: '做了一个插件把 Everything 的文件索引接入 DSH，更快更好地索引文件'
#image: ''
tags: [DSH, Everything, Windows, AI]
category: 'AI工具'
draft: true
#lang: ''
---

在 Windows 上用 DSH（DeepSeek Harness）时，大肥鱼先找文件或者已安装的工具。  
但是通常情况下只靠 `dir`、`Get-ChildItem` 或 `rg --files` 一层层翻目录或者猜测可能的路径，吃很多白饭。  

于是我隆重推出 `dsh-everything-es` 插件，把 [Everything](https://www.voidtools.com/) 的文件索引接入 DSH，注册一个 `search_files` 工具。可以直接按文件名或路径快速索引文件。  

项目地址：<https://github.com/shigu666/dsh-everything-es>  

## 目录  

[1.为什么要做这个插件](#为什么要做这个插件)  
[2.插件能做什么](#插件能做什么)  
[3.安装与前置条件](#安装与前置条件)  
[4.插件工作原理](#插件工作原理)  
[5.可用设置](#可用设置)  
[6.使用示例](#使用示例)  

---

# 为什么要做这个插件  

Everything 在 Windows 上一直是很好用的文件名搜索工具。它通过 NTFS 文件系统的 USN Journal 等机制维护文件索引，搜索时查询的是本地索引，通常不需要每次都重新遍历磁盘。  

大肥鱼默认只能通过终端找文件。常见流程大概是这样：  

1. 智能体先执行 `dir` 或 `Get-ChildItem` 查看当前目录；  
2. 发现目录太多，再缩小范围或加 `-Recurse`；  
3. 输出可能很长，又需要 `Select-Object`、`Where-Object` 等命令过滤；  
4. 如果没找到，还得换路径、换关键词继续试。  

这个过程有几个问题：  

- **慢**：每次都可能重新遍历目录，尤其在机械硬盘或文件很多的目录里更明显。  
- **浪费 token**：命令回显、错误信息、无关文件列表都会进入模型上下文。  
- **结果不稳定**：Windows PowerShell 和 Git Bash 的路径、编码、引号规则不同，容易多绕几步。  
- **模型缺少“找文件”的专用动作**：目录命令既能看到子项，也能看到文件内容摘要，但智能体想要的通常只是一条准确路径。  

既然本机已经有 Everything 索引，就没有必要让智能体每次重新“翻箱倒柜”。插件做的事很直接：把 Everything 的查询能力包装成 DSH 工具，让模型用一次调用完成文件名/路径搜索。  

<!-- 截图占位 1：DSH 插件管理页，显示安装 dsh-everything-es 或填写 GitHub 地址的位置 -->
![在 DSH 中安装 Everything 搜索插件](1.png)

# 插件能做什么  

插件注册的模型工具叫 `search_files`，签名如下：  

```text
search_files({ query, path?, max_results? })
```

- `query`：Everything 查询语句，例如 `package.json`、`*.ts`、`ext:md README`。  
- `path`：可选，把搜索限制在某个目录。不填就搜索整个 Everything 索引。  
- `max_results`：可选，覆盖本次返回数量上限。  

工具返回的是每行一个完整 Windows 路径，同时告诉模型结果是否因为达到上限而被截断。它只查询 Everything 索引中的**文件名和路径**，不会读取文件内容。  

这一点很重要：它解决的是“文件在哪里”，不是“文件里写了什么”。需要全文检索时仍然应该用 `rg` 或 `grep`，两者是互补关系。  

# 安装与前置条件  

## 前置条件  

- 仅支持 **Windows**。插件在非 Windows 平台上不会注册 `search_files`。  
- 本机已安装并运行 **Everything**，且 Everything Service 或主程序能响应 `es.exe` 的 IPC 查询。  
- 需要搜索的磁盘和目录已经加入 Everything 索引。  
- DSH 版本要求为 `>=0.2.1-rc.5`。  

插件自带不同 CPU 架构的 `es.exe` 回退文件，但**不负责安装、启动 Everything，也不负责建立索引**。即使使用插件内置的 CLI，本机仍然需要有**正在运行**的 Everything。  

## 从 GitHub 安装  

在终端执行：  

```bash
dsh plugin --profile web add github:shigu666/dsh-everything-es
```

其中 `web` 是示例 profile，请换成自己实际使用的 profile。也可以打开 DSH 的 **插件 → 添加插件**，填写：  

```text
github:shigu666/dsh-everything-es
```

安装或升级后需要重启 `dsh web`，因为 Host 侧插件只在启动时装载；页面再按 `Ctrl+Shift+R` 刷新。  

升级和卸载命令：  

```bash
dsh plugin --profile web update dsh-everything-es
dsh plugin --profile web remove dsh-everything-es
```

# 插件工作原理  

整体流程可以概括为：  

```text
模型调用 search_files
        │
        ▼
DSH Host 插件校验参数、解析路径、定位 es.exe
        │
        ▼
es.exe 查询正在运行的 Everything 本地索引
        │
        ▼
结果写入临时 UTF-8 文件
        │
        ▼
插件解析路径列表，返回给模型
```

具体来说，插件做了这些事：  

## 1. 在 Host 侧注册工具  

插件通过 DSH 的 Host 工具注册表注册 `search_files`，并注入 `tools`、`subprocess`、`workingDirectory` 三个服务。  
搜索进程通过 Host 的 `ctx.subprocess` 启动，因此会沿用 DSH 内置工具相同的子进程策略，包括环境清理、超时和进程终止处理。  

插件只注册工具，不会挂载 agent preset，也不会改动其他插件的配置行。  

## 2. 找到可用的 es.exe  

`es.exe` 是 Everything 提供的命令行查询工具。插件按以下顺序解析可执行文件：  

1. 设置中显式填写的 `esPath`。填写后只使用这个路径，路径无效会直接报错，不会静默回退。  
2. Windows 常见的 Everything 安装目录，例如 `C:\Program Files\Everything\es.exe`、`D:\Program Files\Everything\es.exe` 等。  
3. `PATH` 中的 `es.exe` 或 `es`。  
4. 插件内置的、与当前 DSH 进程架构匹配的 `es.exe`。  

内置版本覆盖 x64、x86、ARM64 和 ARM32；ARM64 还会尝试 x64 模拟，ARM32 会尝试 x86 模拟。  

## 3. 把工具参数变成 Everything 查询  

插件会把会话工作目录作为子进程的 `cwd`。如果模型传了相对路径，`path` 也会基于这个工作目录解析。  

实际执行的命令形态类似：  

```text
es.exe -n <返回上限> [-path <搜索目录>] -export-txt <临时文件> -utf8-bom <查询语句>
```

其中：  

- `-n` 限制最多返回多少个结果；  
- `-path` 只在指定目录下搜索；  
- `-export-txt` 把结果写入临时文件；  
- `-utf8-bom` 以 UTF-8 BOM 格式导出，避免 Windows ANSI 代码页把中文路径弄乱。  

查询语句始终作为最后一个参数传入，不会和 `es.exe` 的选项混在一起。对于以 `-` 或 `/` 开头的查询，插件会用双引号包裹，避免模型输入的查询被错误解释成命令行选项。  

## 4. 解析结果并提示截断  

查询完成后，插件读取临时文件，去掉 BOM 和 CRLF 换行，得到完整路径列表，然后清理临时目录。返回结构包含：  

- `paths`：匹配到的路径；  
- `total`：本次实际返回的数量；  
- `truncated`：是否达到返回上限；  
- `note`：没有匹配项时的提示。  

如果结果数量达到上限，模型会看到“结果已截断”的提示。这样它就知道应该缩小查询范围、增加 `path`，而不是误以为世界上只有这么多文件。  

整个过程中，插件只读取 Everything 导出的路径文本，不会读取目标文件内容。  

<!-- 截图占位 2：插件设置页，展示 esPath、maxResults、timeoutMs 三个配置项 -->
![Everything 搜索插件设置页](2.png)

# 可用设置  

打开 **插件 → 已安装的插件 → Everything 搜索 → 配置**，可以修改以下设置：  

| 字段 | 默认值 | 说明 |
| :--- | :---: | :--- |
| `esPath` | 空 | 显式指定 `es.exe` 路径，支持 `D:/...` 或 Git Bash 风格的 `/d/...`。留空时自动按常见安装目录、`PATH`、插件内置文件的顺序查找。 |
| `maxResults` | `50` | 单次最多返回的路径数，范围 1–1000。 |
| `timeoutMs` | `15000` | 单次 `es` 查询的最长运行时间，超时视为失败，范围 1–120000 毫秒。 |

设置保存后，下一次搜索就会生效，不需要重新安装插件。  

也可以直接把配置写在 profile patch 中：  

```yaml
- id: everything-search
  config:
    esPath: D:/Program Files/Everything/es.exe
    maxResults: 50
    timeoutMs: 15000
```

如果自动查找能正常工作，`esPath` 可以留空。只有出现“找不到 es.exe”或想使用特定的二进制文件时，才需要手动填写。  

# 使用示例  

安装完成后，智能体可以在需要定位文件时调用工具。例如：  

```text
search_files({ query: "package.json" })
```

在指定目录内找 Markdown 文件：  

```text
search_files({
  query: "ext:md",
  path: "src/content/posts"
})
```

找 TypeScript 源文件，并把返回数量限制为 20：  

```text
search_files({
  query: "*.ts",
  path: "src",
  max_results: 20
})
```

Everything 支持的普通文本、通配符、`ext:` 等语法都可以继续使用。查询范围越明确，返回结果越少，智能体后续处理也越省 token。  

<!-- 截图占位 3：对话中智能体调用 search_files 并返回 Windows 路径的界面 -->
![智能体调用 search_files 的返回结果](3.png)
