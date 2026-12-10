---
title: 为 DSH 加上 Everything，让大肥鱼少吃白饭
published: 2026-12-09
description: '做了一个插件把 Everything 的文件索引接入 DSH，更快更好地索引文件'
#image: ''
tags: [DSH, Everything, Windows, AI]
category: 'AI工具'
#draft: false
#lang: ''
---

在 Windows 上用 DSH（DeepSeek Harness）时，大肥鱼先找文件或者已安装的工具。  
但是通常情况下只能 `dir`、`Get-ChildItem` 或 `rg --files` 翻目录或者猜可能的路径，会吃很多白饭。  

于是我隆重推出 `dsh-everything-es` 插件，把 [Everything](https://www.voidtools.com/) 的文件索引接入 DSH，注册一个 `search_files` 工具。可以直接按文件名或路径快速索引文件。  

::github{repo="shigu666/dsh-everything-es"}

## 目录  

[1.为什么要做这个插件](#为什么要做这个插件)  
[2.插件能做什么](#插件能做什么)  
[3.安装与前置条件](#安装与前置条件)  
[4.工作原理](#工作原理)  
[5.可用设置](#可用设置)  
[6.使用示例](#使用示例)  

---

# 为什么要做这个插件  

Everything 在 Windows 上一直是很好用的文件名搜索工具。它通过 NTFS 文件系统的 USN Journal 等机制维护文件索引，搜索时查询的是本地索引，通常不需要每次都重新遍历磁盘。  

大肥鱼默认只能通过终端查找文件，这个过程有几个问题：  

- **慢**：每次都可能重新翻目录，尤其是想找Python这种环境的时候。  
- **浪费白饭**：猜测一个可能的地方找不到就一直猜，猛猛吃白饭。  

既然本机已经有 Everything 索引，就没必要让大肥鱼去乱翻乱猜。插件将 Everything 的查询能力封装为 DSH 工具，只需调用一次，就能完成文件名或路径搜索。  

![插件页](1.png)

# 插件能做什么  

插件注册的模型工具叫 `search_files`，签名如下：  

```text
search_files({ query, path?, max_results? })
```

- `query`：Everything 查询语句，例如 `package.json`、`*.ts`、`ext:md README`。  
- `path`：可选，把搜索限制在某个目录。不填就搜索整个 Everything 索引。  
- `max_results`：可选，覆盖本次返回数量上限。  

工具返回的是每行一个完整 Windows 路径，同时告诉模型结果是否因为达到上限而被截断。它只查询 Everything 索引中的**文件名和路径**，不会读取文件内容。  

需要注意，`search_files` 解决的是“文件在哪里”，而不是“文件里写了什么”。如果需要查看文件内容，那就不是本插件该考虑的事情了。~~何况读内容比找简单多了~~  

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

## 从源码安装  

```bash
git clone https://github.com/shigu666/dsh-everything-es.git
dsh plugin --profile web add ./dsh-everything-es
```

> [!TIP]
> 其中 `web` 是示例 profile，请换成自己实际使用的 profile。  

也可以打开 DSH 页面的 **插件 → 添加插件**，填写：  

```text
github:shigu666/dsh-everything-es
```

安装或升级后需要重启 `dsh web`，因为 Host 侧插件只在启动时装载；页面再按 `Ctrl+Shift+R` 刷新。  

升级和卸载命令：  

```bash
dsh plugin --profile web update dsh-everything-es
dsh plugin --profile web remove dsh-everything-es
```

# 工作原理  

插件的调用流程如下：  

:::steps

1. **模型调用 search_files**

2. **DSH Host 插件校验参数、解析路径、定位 es.exe**

3. **es.exe 查询正在运行的 Everything 本地索引**

4. **结果写入临时 UTF-8 文件**

5. **插件解析路径列表，返回给模型**

:::

插件的实现主要包括以下几个部分：  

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

path 参数省略时插件会搜索整个 Everything 索引。如果传了相对路径，则会基于当前会话工作目录解析。  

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

如果结果数量达到上限，模型会看到“结果已截断”的提示。模型可以据此缩小查询范围或调整 `path`，避免将当前返回结果误认为全部匹配项。  

整个过程中，插件只读取 Everything 导出的路径文本，不会读取目标文件内容。  

# 可用设置  

打开 **插件 → 已安装的插件 → Everything 搜索 → 配置**，可以修改以下设置：  

| 字段 | 默认值 | 说明 |
| :---: | :---: | :--- |
| `esPath` | 空 | 显式指定 `es.exe` 路径，支持 `D:/...` 或 Git Bash 风格的 `/d/...`。留空时自动按常见安装目录、`PATH`、插件内置文件的顺序查找。 |
| `maxResults` | `50` | 单次最多返回的路径数，范围 1–1000。 |
| `timeoutMs` | `15000` | 单次 `es` 查询的最长运行时间，超时视为失败，范围 1–120000 毫秒。 |

![插件设置页](2.png)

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

![模型调用成功示例对话](3.png)
![调用成功详情](4.png)

## 调用失败示例  

![模型调用失败示例对话](5.png)
![调用失败详情](6.png)

Everything 支持的普通文本、通配符、`ext:` 等语法都可以继续使用。合理设置查询条件和搜索范围，可以减少无关结果，也能降低后续处理的 token 消耗。  
