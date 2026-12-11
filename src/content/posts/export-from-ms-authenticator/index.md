---
title: 从 Microsoft Authenticator 导出 TOTP 密钥
published: 2026-12-11
description: '导出微软验证器里的密钥，掌控自己的验证码'
#image: ''
tags: [两步验证, Microsoft Authenticator, TOTP, 2FA]
category: 'Android'
draft: false
#lang: ''
---

微软即将调整验证器的备份方法，为了安全起见避免三哥的屎山导致密钥丢失，把密钥提取出来，如果可能放到别的验证器里。  
如果不关心应该怎么导出只想快点导出，可以移步[一键导出🚀](#一键导出)  

## 目录  
[1. 理论准备](#理论准备)  
[2. 环境和工具准备](#环境和工具准备)  
[3. 开始提取](#开始提取)  
[4. 验证结果](#验证结果)  
[5. 一键导出🚀](#一键导出)  

---


# 理论准备
Microsoft Authenticator 的 Android 包名是 `com.azure.authenticator`，应用数据目录为`/data/data/com.azure.authenticator`  
查资料得：真正保存 TOTP 账户的是 SQLite 数据库在 `/data/data/com.azure.authenticator/databases/PhoneFactor`  
由于数据库使用 WAL 模式，实际还会同时存在`PhoneFactor-wal`和`PhoneFactor-shm`，如果只复制主数据库而漏掉 WAL，就可能丢失最近一次同步或修改的账户。  

<p id="accounts表主要内容"></p>

数据库中保存账号的核心表是 `accounts`，主要字段如下：  

| 字段 | 含义 |
| :---: | :--- |
| `_id` | 账户 ID |
| `name` | 发行方或显示名称 |
| `username` | 账号用户名 |
| `oath_secret_key` | TOTP 密钥 |
| `oath_enabled` | 应用内是否启用 TOTP |
| `account_type` | 账号类型，微软账号为 `1` |

普通第三方账号和 Microsoft 账户的存储方式和验证码生成机制不同：  

- 普通第三方 OATH 账户的 `oath_secret_key` 通常直接保存为 Base32  
- 微软账号的 `oath_secret_key` 通常保存为 Base64 编码的原始密钥  
- 微软账号的8位验证码也是sha1算法只是使用6位  

所以导出到标准 `otpauth://` 时：  

- 普通第三方账号：algorithm=SHA1、digits=6、period=30  
- 微软账号：algorithm=SHA1、digits=8、period=30  

> [!NOTE]
> 数据库结构里还能看到 `encrypted_oath_secret_key` 字段。在新版本中，密钥可能被加密保存，届时本文步骤可能不适用。


# 环境和工具准备
- 需要导出的设备连接到工作机器或工作虚拟机直通USB  
- 安卓设备已 root并开启 USB 调试，可通过 `su` 获取 root shell  

## 检查ADB连接情况  

由于我使用Linux虚拟机工作且当时使用的用户的**不是root**，所以存在一个问题：  
```text
no permissions (user xxx is not in the plugdev group)
```

根据提示将当前用户加入`plugdev`组并重启adb服务  
```bash
sudo usermod -aG plugdev $USER
adb kill-service
adb devices
```

发现问题变成了：  
```text
no permissions (missing udev rules? user is in the plugdev group)
```

安装预制的udev规则集，然后重启adb服务  
```bash
sudo apt install install android-sdk-platform-tools-common -y
adb kill-service
adb devices
```

发现问题不变，考虑其他可能：预制规则可能没包含当前设备  
那么测试一下规则  
```bash
# 通过lsusb查看USB设备的Vendor ID，例如12d1:107e就是12d1
lsusb
# 然后查找Vendor ID是否出现
grep "12d1" /usr/lib/udev/rules.d/51-android.rules
```
输出如下；  
```text
ATTR{idVendor}!="12d1", GOTO="not_Huawei"
```
也就是存在但是规则有问题，那么手动添加一个正确规则  
```bash
# 为特定厂商的设备赋予 plugdev 组读写权限
sudo nano /etc/udev/rules.d/60-android-custom.rules
# 写入以下内容
# SUBSYSTEM=="usb", ATTR{idVendor}=="12d1", MODE="0660", GROUP="plugdev", TAG+="uaccess"
# 确保文件权限正确
sudo chmod a+r /etc/udev/rules.d/60-android-custom.rules
# 然后重新加载并触发 udev 规则
sudo udevadm control --reload-rules
sudo udevadm trigger
# 重启adb服务
adb kill-server
adb devices
```
现在正常了，可以下一步了  

# 开始提取

## 连接设备并确认 root

先用 USB 连接设备，确认 adb 能识别后确认 root shell 可用：
```bash
adb shell 'su -c id'
```
正常时输出为：  
```text
uid=0(root) gid=0(root) groups=0(root) context=u:r:magisk:s0
```
如果无法执行su，那就需要检查root状态了。  

## 停止应用并复制数据库  
先停止 Microsoft Authenticator，避免复制过程中应用继续写入数据库：   
```bash
adb shell am force-stop com.azure.authenticator
```
接着在设备的 `/data/local/tmp` 下创建临时目录，并使用root复制主数据库和 WAL 文件：   
```bash
adb shell
su
mkdir -m 700 /data/local/tmp/totp_export
cp /data/data/com.azure.authenticator/databases/PhoneFactor /data/local/tmp/totp_export/
cp /data/data/com.azure.authenticator/databases/PhoneFactor-wal /data/local/tmp/totp_export/
cp /data/data/com.azure.authenticator/databases/PhoneFactor-shm /data/local/tmp/totp_export/
chmod 600 /data/local/tmp/totp_export/*
```

## 把数据库传到工作机  
直接从 `/data/local/tmp` 拉取 root 文件可能受到权限限制，因此先把数据库移到普通目录，再打包，再用adb pull拉取文件：  
```bash
# 在手机上的rootshell中执行（上一步不退出shell）
mv /data/local/tmp/totp_export /sdcard/
# 然后退出手机上的shell，应当是按两次Ctrl + A + D
adb pull /sdcard/totp_export ./
# 删除手机上复制的数据库文件
adb shell 'su -c "rm -r /sdcard/totp_export"'
```

传输完成后，`./totp_export` 目录里应该有：`PhoneFactor` `PhoneFactor-wal` `PhoneFactor-shm`这三个文件。并且必须放在同一个目录中，SQLite 才能根据 WAL 还原出最新数据。 

## 打开数据库
用sqlite3或其它数据库软件打开拉取到工作机的数据库  
查看accounts表，根据上文的[accounts表主要内容](#accounts表主要内容)来导出数据，并根据不同**账号类型**拼接`otpauth://`链接

普通账户： 
1. 将 `oath_secret_key` 去除末尾的 `=`； 
2. 统一转为大写； 
3. 校验只包含 Base32 字符 `A-Z2-7`； 
4. 使用 `SHA1、6 位、30 秒` 参数生成 `otpauth://` 链接  

微软账号：
1. 将 `oath_secret_key` 进行Base64 解码得到原始字节； 
2. 再将原始字节编码为 Base32，并去掉末尾的 `=`； 
3. 使用 `SHA1、8 位、30 秒` 参数生成 `otpauth://` 链接。 

## 生成链接  
注意`issuer:account` 和 `issuer` 参数都要做 URL 编码
```text
otpauth://totp/Issuer%3Aaccount?secret=BASE32SECRET&issuer=Issuer&algorithm=SHA1&digits=6&period=30
``` 
也可以将拼接好的链接编码为二维码，这样方便导入  

# 验证结果
使用验证器应用导入已导出的TOTP信息，查看生成的验证码是否与原本微软验证器生成的一致  

> [!TIP]
> 微软账号使用8位数字，若验证使用的应用仅支持6位数字，只需验证后6位与微软验证器一致即为正确密钥，但是正常使用仍需使用支持8位的验证器  

# 一键导出🚀  
为了便于导出，我做了一个脚本可以一键导出  
[点击前往查看](https://openlist.shigu.cc/shared/%E4%BB%8E%E5%BE%AE%E8%BD%AF%E9%AA%8C%E8%AF%81%E5%99%A8%E5%AF%BC%E5%87%BA%E5%AF%86%E9%92%A5%E8%84%9A%E6%9C%AC/export_from_ms.sh)

工作条件：  

| 操作系统 | 环境要求 | 备注 |
| :---: | :--- | :--- |
| Windows | 使用Git Bash执行，当前目录下或PATH中有adb，已安装Python3（需要在PATH中） | 无Python只能提取数据库，无法导出可以直接被其他应用导入到链接列表或json |
| Linux | 已安装adb工具包~~和Python3~~ | 真的会有不自带Python3的发行版吗 |
| MacOS | 不知道 | 我没有Mac，可以V我一台我试试 |

一键导出脚本下载链接：  
[OpenList](https://openlist.shigu.cc/d/shared/%E4%BB%8E%E5%BE%AE%E8%BD%AF%E9%AA%8C%E8%AF%81%E5%99%A8%E5%AF%BC%E5%87%BA%E5%AF%86%E9%92%A5%E8%84%9A%E6%9C%AC/export_from_ms.sh)
