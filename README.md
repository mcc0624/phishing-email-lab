# 🎣 钓鱼邮件演练平台部署指南

> **网络安全教学专用 — GoPhish + 邮件发送系统 一键部署方案**

---

## 📋 项目简介

本项目提供了一套完整的**钓鱼邮件演练部署方案**，面向网络安全教学场景。包含三种部署方式，适用于不同操作系统和环境需求：

- **方案 A**：GoPhish + 第三方 SMTP 中继（推荐，兼容所有 Linux）
- **方案 B**：GoPhish + EwoMail 自建邮件服务器（CentOS 7 专用）
- **方案 C**：Docker 快速部署（适用于所有 Linux，含 Kali）

每种方案均包含从环境准备、软件安装、配置到启动运行的完整步骤说明，以及常见问题的排查指南。

---

## ⚠️ 法律与道德声明

**本仓库所有内容仅限以下场景使用：**

- ✅ 授权的企业内部网络安全测试
- ✅ 高校网络安全课程教学
- ✅ 经书面授权的渗透测试演练
- ✅ 个人学习与研究

**严禁以下行为：**

- ❌ 未经授权的网络攻击
- ❌ 盗取他人账号、隐私信息
- ❌ 发送垃圾邮件、诈骗邮件
- ❌ 任何违反《中华人民共和国网络安全法》的行为

> **使用本工具造成的任何法律后果由使用者自行承担。**

---

## 🖥️ 环境要求

| 部署方案 | 支持系统 | 内存要求 | 硬盘 | 其他要求 |
|---------|---------|---------|------|---------|
| **方案 A**（第三方 SMTP） | Kali Linux / Ubuntu / Debian / CentOS / 任何 Linux | ≥ 512MB | 100MB | 无 |
| **方案 B**（自建邮件服务器） | **仅 CentOS 7** | **≥ 2GB** | **≥ 20GB** | 需要域名 + 公网 IP |
| **方案 C**（Docker） | 任何安装 Docker 的 Linux（含 Kali） | ≥ 1GB | 5GB | 需要 Docker |

---

## 🚀 快速开始

### 方案 A：GoPhish + 第三方 SMTP 中继 🔥 推荐

适用于所有 Linux 发行版，无需域名和公网 IP。

```
1. 下载安装 GoPhish
2. 修改配置监听 0.0.0.0:3333
3. 启动 GoPhish，记下初始密码
4. 访问 https://<IP>:3333 进入管理后台
5. 配置 Sending Profile（使用 QQ/163/Gmail 等 SMTP 授权码）
6. 创建邮件模板、目标列表、启动演练
```

**支持的第三方 SMTP：**

| 邮箱 | SMTP 服务器 | 端口 | 加密 |
|-----|------------|------|------|
| QQ 邮箱 | `smtp.qq.com` | 465 | SSL |
| 163 邮箱 | `smtp.163.com` | 465 | SSL |
| Gmail | `smtp.gmail.com` | 587 | STARTTLS |
| Outlook | `smtp-mail.outlook.com` | 587 | STARTTLS |

### 方案 B：GoPhish + EwoMail 自建邮件服务器

仅支持 CentOS 7，需要域名和公网 IP。

```
1. 修复 CentOS 7 yum 源（已 EOL）
2. 安装 EwoMail（需提供域名）
3. 配置邮件服务器
4. 安装 GoPhish（必须使用 v0.11.0，兼容 GLIBC 2.17）
5. 配置 GoPhish 使用本地 EwoMail 发信（无需认证）
6. 配置 SPF/DKIM/DMARC 记录
7. 创建钓鱼活动
```

### 方案 C：Docker 部署

适用于任何安装了 Docker 的系统，包括 Kali Linux。

```bash
# GoPhish
docker run -d --name gophish -p 3333:3333 -p 80:80 \
  -v ~/gophish-data:/data \
  gophish/gophish:latest

# MailDev（测试收信，不实际发信）
docker run -d --name maildev -p 25:25 -p 1080:1080 \
  maildev/maildev
```

---

## 📖 详细文档

完整的部署步骤详见：[SKILL-phishing-deploy.md](./SKILL-phishing-deploy.md)

文档包含：

- ✅ **前置询问清单** — 部署前需要向用户确认的信息
- ✅ **三种方案详细步骤** — 从安装到配置的完整流程
- ✅ **常见问题排查** — 邮件发不出、收不到、密码忘了等
- ✅ **敏感信息检查清单** — 演练结束后的清理指南

---

## ❓ 常见问题

<details>
<summary><b>邮件发不出去怎么办？</b></summary>

**方案 A（第三方 SMTP）：**
1. 确认 SMTP 服务器地址和端口正确
2. 确认使用的是**授权码**而不是邮箱密码
3. 确认邮箱已开启 SMTP 服务
4. 检查防火墙是否拦截了出站连接

**方案 B（自建 EwoMail）：**
1. 确认 Postfix 服务运行中：`systemctl status postfix`
2. 检查 25 端口监听：`ss -tlnp | grep :25`
3. 查看邮件日志：`tail -100 /var/log/maillog`
4. 如果外部拒收，检查 SPF 记录是否配置正确
</details>

<details>
<summary><b>GoPhish 密码忘了怎么办？</b></summary>

```bash
# 查看 GoPhish 日志获取初始密码
journalctl -u gophish --no-pager | grep password

# 或直接删除数据库重置
rm /opt/gophish/gophish.db
# 重启后会生成新密码
```
</details>

<details>
<summary><b>为什么自建邮件服务器发的邮件被拒收？</b></summary>

主流邮箱（QQ/163/Gmail/Outlook）都有 SPF/DKIM/DMARC 校验机制。如果使用自建邮件服务器发信，必须：
1. 配置正确的 SPF 记录（TXT 记录声明你的发信 IP）
2. 配置 DKIM 签名
3. 确保服务器 IP 不在黑名单中
4. 配置反向 DNS（PTR 记录）
</details>

<details>
<summary><b>为什么第三方 SMTP 中继的 From 地址不能改？</b></summary>

第三方 SMTP 服务商（QQ/163/Gmail 等）在发信时会校验发件人身份，From 地址必须与 SMTP 认证账号一致，否则会报错或被替换。这是邮件服务商的安全机制。
</details>

<details>
<summary><b>Kali Linux 上推荐用哪种方案？</b></summary>

推荐**方案 A**（第三方 SMTP 中继）或**方案 C**（Docker）。Kali 不适合运行 EwoMail（方案 B 仅支持 CentOS 7）。
</details>

---

## 🧹 演练结束后的清理

演练完成后，请务必检查并清除以下敏感信息：

- [ ] GoPhish 初始密码（日志中）
- [ ] SMTP 授权码
- [ ] 数据库连接密码
- [ ] 服务器 SSH 密码
- [ ] API Key
- [ ] 目标邮箱地址列表
- [ ] 邮件模板中涉及的敏感信息
- [ ] 服务器上残留的日志文件

---

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request 改进本指南。请确保：

1. 不包含任何真实 IP、域名、密码等敏感信息
2. 不包含用于非法攻击的技术细节
3. 所有修改须符合法律法规和道德准则

---

## 📄 许可证

本项目仅供网络安全教学与研究使用。禁止用于任何非法用途。

---

## ⭐ 免责声明

**本仓库作者不对以下情况承担任何责任：**

1. 使用者违反适用法律的行为
2. 因使用本指南造成的直接或间接损失
3. 第三方通过本指南获取的信息所衍生的任何行为

请合理、合法地使用本指南提供的技术方案。
