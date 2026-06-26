# 钓鱼邮件平台部署 Skill

## 概述

部署 GoPhish + 邮件发送系统，用于网络安全教学场景中的钓鱼邮件演练。

## 法律与道德声明

**⚠️ 重要：此工具仅用于授权的网络安全教学与测试。**
- 必须获得目标系统所有者的**书面授权**
- 禁止用于未授权的网络攻击
- 演练结束后应及时清理数据和日志
- 建议在邮件中添加「网络安全演练」标识

## 前置询问

在执行部署前，**必须**先向用户确认以下信息：

### 1. 操作系统

> **向用户提问：** 你使用的是哪个操作系统？
> - `kali` — Kali Linux（推荐，GoPhish原生支持）
> - `centos` — CentOS 7/8
> - `ubuntu` / `debian` / 其他
>
> **注意：** 如果需要部署完整的邮件服务器（EwoMail），**必须使用 CentOS 7**。如果使用 Kali 或其他系统，只能使用 GoPhish + 第三方 SMTP 中继方案。

### 2. 部署方案选择

> **向用户提问：** 你想用哪种方式发信？
> - **方案 A：GoPhish + 第三方 SMTP 中继** 🔥 推荐
>   - 任何系统都能用
>   - 需要第三方邮箱的 SMTP 授权码（QQ/163/Gmail/Outlook 等）
>   - 发件人地址会被锁定为第三方邮箱
> - **方案 B：GoPhish + 自建邮件服务器（EwoMail）**
>   - **仅 CentOS 7 支持**
>   - 可以自定义任意发件人地址（伪造 From）
>   - 需要域名 + 公网 IP + 配置 SPF/DKIM 才能投递到外部邮箱

### 3. 如果选择方案 A（第三方 SMTP 中继）

> **需要向用户确认以下信息：**
> - 使用哪个邮箱服务商的 SMTP？（QQ / 163 / Gmail / Outlook）
> - 邮箱地址是什么？（如 `example@qq.com`）
> - 是否已经开启了该邮箱的 SMTP 服务并生成了授权码？
>   - QQ邮箱：设置 → 账户 → 开启 POP3/SMTP → 生成授权码
>   - 163邮箱：设置 → POP3/SMTP/IMAP → 开启 → 设置授权码
>   - Gmail：需要开启"允许不够安全的应用"或使用 App Passwords

### 4. 如果选择方案 B（自建邮件服务器）

> **需要向用户确认以下信息：**
> - 是否使用的是 **CentOS 7**？（其他系统不支持 EwoMail）
> - 是否拥有一个**域名**？（EwoMail安装时需要，如 `example.com`）
> - 服务器是否有**公网 IP**？
> - 是否可以在域名 DNS 管理中添加 SPF 记录？

### 5. 目标信息

> **向用户询问（教学场景下）：**
> - 演练目标邮箱地址是什么？
> - 发件人显示名想写什么？（如"学校信息化中心"、"QQ安全中心"）
> - 邮件主题和内容大概方向是什么？

---

## 部署流程

### 方案 A：GoPhish + 第三方 SMTP 中继（推荐，兼容所有系统）

适合 Kali Linux / Ubuntu / CentOS 等所有 Linux 发行版。

#### 步骤 1：安装 GoPhish

```bash
# 下载最新版 GoPhish
cd /opt
wget https://github.com/gophish/gophish/releases/download/v0.12.1/gophish-v0.12.1-linux-64bit.zip
unzip gophish-v0.12.1-linux-64bit.zip -d gophish
cd gophish
chmod +x gophish
```

> **Kali 系统注：** 如果 `wget` 下载遇到证书问题，加 `--no-check-certificate` 参数。如果 GLIBC 版本不兼容（CentOS 7 会报错），改用 v0.11.0：
> ```bash
> wget https://github.com/gophish/gophish/releases/download/v0.11.0/gophish-v0.11.0-linux-64bit.zip
> ```

#### 步骤 2：配置 GoPhish

编辑 `config.json`：
```json
{
    "admin_server": {
        "listen_url": "0.0.0.0:3333",
        "use_tls": true
    },
    "phish_server": {
        "listen_url": "0.0.0.0:80",
        "use_tls": false
    },
    "db_name": "sqlite3",
    "db_path": "gophish.db"
}
```

#### 步骤 3：启动 GoPhish

```bash
./gophish &
```

记录控制台输出的初始密码，格式如：
```
Please login with the username admin and the password xxxxxxxxxxxxxxxx
```

#### 步骤 4：访问管理后台

```
https://<服务器IP>:3333
账号: admin
密码: 控制台输出的密码
```

#### 步骤 5：配置 Sending Profile

在 GoPhish 网页管理后台中：

1. **Sending Profiles** → **New Profile**
2. 填写 SMTP 信息：

| 字段 | 填写内容 |
|------|---------|
| Name | 自定义 |
| SMTP Host | 根据邮箱商填写 |
| Username | 你的邮箱地址 |
| Password | **授权码**（不是邮箱密码） |
| From Address | 你的邮箱地址 |

**各邮箱 SMTP 配置参考：**

| 邮箱 | SMTP 服务器 | 端口 | 加密 |
|-----|------------|------|------|
| QQ | `smtp.qq.com` | 465 | SSL |
| 163 | `smtp.163.com` | 465 | SSL |
| Gmail | `smtp.gmail.com` | 587 | STARTTLS |
| Outlook | `smtp-mail.outlook.com` | 587 | STARTTLS |

#### 步骤 6：发送测试邮件

1. 创建 Email Template（邮件模板）
2. 创建 Landing Page（钓鱼落地页，可选）
3. 创建 Users & Groups（目标用户列表）
4. 创建 Campaign（活动）→ 选择 Sending Profile → 启动

---

### 方案 B：GoPhish + EwoMail 自建邮件服务器（仅 CentOS 7）

**前置条件：**
- CentOS 7 系统
- 一个域名（如 `example.com`）
- 公网 IP（用于外部邮件投递）
- 服务器内存建议 ≥ 2GB

#### 步骤 1：系统初始化

```bash
# 修复 CentOS 7 yum 源（已 EOL，使用 vault 归档）
cd /etc/yum.repos.d
mkdir -p backup && mv *.repo backup/ 2>/dev/null

cat > CentOS-Vault.repo << 'REPO'
[base]
name=CentOS-7 - Base
baseurl=https://mirrors.aliyun.com/centos-vault/7.9.2009/os/x86_64/
gpgcheck=1
gpgkey=https://mirrors.aliyun.com/centos-vault/7.9.2009/os/x86_64/RPM-GPG-KEY-CentOS-7
[extras]
name=CentOS-7 - Extras
baseurl=https://mirrors.aliyun.com/centos-vault/7.9.2009/extras/x86_64/
gpgcheck=1
gpgkey=https://mirrors.aliyun.com/centos-vault/7.9.2009/os/x86_64/RPM-GPG-KEY-CentOS-7
[updates]
name=CentOS-7 - Updates
baseurl=https://mirrors.aliyun.com/centos-vault/7.9.2009/updates/x86_64/
gpgcheck=1
gpgkey=https://mirrors.aliyun.com/centos-vault/7.9.2009/os/x86_64/RPM-GPG-KEY-CentOS-7
[epel]
name=Extra Packages for Enterprise Linux 7
baseurl=https://mirrors.aliyun.com/epel/7/x86_64/
gpgcheck=0
enabled=1
REPO

yum clean all && yum makecache
yum install -y git unzip wget telnet

# 可选：添加 swap（如果内存不足 2GB）
dd if=/dev/zero of=/swapfile bs=1M count=4096
chmod 600 /swapfile && mkswap /swapfile && swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab

# 配置 yum 自动确认
echo 'assumeyes=1' >> /etc/yum.conf

# 关闭 SELinux
sed -i 's/^SELINUX=enforcing/SELINUX=disabled/' /etc/selinux/config

# 放行防火墙端口
systemctl start firewalld
firewall-cmd --add-port={25/tcp,80/tcp,143/tcp,443/tcp,465/tcp,587/tcp,993/tcp,8000/tcp,8010/tcp,3333/tcp,8080/tcp} --permanent
firewall-cmd --reload
```

#### 步骤 2：安装 EwoMail

```bash
# 克隆 EwoMail（国内网络用 Gitee，国外用 GitHub）
git clone https://gitee.com/laowu5/EwoMail.git /root/EwoMail

# 执行安装（替换 YOUR_DOMAIN 为你的域名，例如 example.com）
cd /root/EwoMail/install
sh ./start.sh YOUR_DOMAIN
```

安装完成后：
- 邮箱管理后台：`http://<服务器IP>:8010`（默认账号 `admin`，密码 `ewomail123`）
- Web 邮箱：`http://<服务器IP>:8000`

#### 步骤 3：修改 EwoMail 配置

```bash
vim /ewomail/www/ewomail-admin/core/config.php
```

修改 `url` 和 `webmail_url` 为你的服务器 IP 或域名：
```php
'url' => 'http://<服务器IP>:8010',
'webmail_url' => 'http://<服务器IP>:8000',
```

#### 步骤 4：添加 hosts 记录（如果域名未解析）

```bash
echo '127.0.0.1 mail.YOUR_DOMAIN smtp.YOUR_DOMAIN imap.YOUR_DOMAIN' >> /etc/hosts
```

#### 步骤 5：安装 GoPhish

```bash
# 重要：CentOS 7 的 GLIBC 版本较低，必须使用 GoPhish v0.11.0
cd /opt
wget https://github.com/gophish/gophish/releases/download/v0.11.0/gophish-v0.11.0-linux-64bit.zip
unzip gophish-v0.11.0-linux-64bit.zip -d gophish
cd gophish
chmod +x gophish
```

修改 `config.json`，将 `admin_server.listen_url` 改为 `0.0.0.0:3333`。

#### 步骤 6：启动 GoPhish

```bash
./gophish &
```

#### 步骤 7：配置 GoPhish Sending Profile

在 GoPhish 管理后台创建 Sending Profile：

| 字段 | 填写 |
|------|------|
| SMTP Host | `127.0.0.1:25`（本机 EwoMail） |
| Username | 留空 |
| Password | 留空 |
| From Address | **可任意填写**，如 `security@target.edu.cn` |

> **注意：** 通过本机 EwoMail（localhost:25）发信不需要认证，From 地址可以任意伪造。

#### 步骤 8：配置 DNS SPF 记录（如需投递到外部邮箱）

在域名 DNS 管理中添加 TXT 记录：
```
TXT  @  v=spf1 ip4:<你的公网IP> ~all
```

否则主流邮箱（QQ/163/Gmail/Outlook）会因 SPF 校验失败而拒收。

#### 步骤 9：创建钓鱼活动

1. **Email Templates** → 新建邮件模板
2. **Landing Pages** → 新建钓鱼落地页（可选）
3. **Users & Groups** → 添加目标邮箱
4. **Campaigns** → 新建活动，选择 Sending Profile → 启动

---

### 方案 C：Docker 部署（适用于所有 Linux 系统，含 Kali）

如果学生熟悉 Docker，可以使用 Docker 方式同时部署 GoPhish + 邮件服务器（无需 CentOS）。

#### GoPhish Docker

```bash
docker run -d --name gophish -p 3333:3333 -p 80:80 \
  -v ~/gophish-data:/data \
  gophish/gophish:latest
```

#### MailDev（用于测试收信，不实际发信）

```bash
docker run -d --name maildev -p 25:25 -p 1080:1080 \
  maildev/maildev
```

MailDev 会捕获所有发出的邮件并提供 Web 界面查看，适合**内网教学演示**。

#### 完整的 Docker Compose

```yaml
# docker-compose.yml
version: '3'
services:
  gophish:
    image: gophish/gophish:latest
    ports:
      - "3333:3333"
      - "80:80"
    volumes:
      - ./gophish-data:/data
  maildev:
    image: maildev/maildev
    ports:
      - "25:25"
      - "1080:1080"
```

---

## 常见问题

### Q：邮件发不出去怎么办？

**方案 A（第三方 SMTP 中继）：**
1. 确认 SMTP 服务器地址和端口正确
2. 确认使用的是**授权码**而不是邮箱密码
3. 确认邮箱已开启 SMTP 服务
4. 检查防火墙是否拦截了出站连接

**方案 B（自建 EwoMail）：**
1. 确认 Postfix 服务运行中：`systemctl status postfix`
2. 检查 25 端口监听：`ss -tlnp | grep :25`
3. 查看邮件日志：`tail -100 /var/log/maillog`
4. 如果外部拒收，检查 SPF 记录是否配置正确

### Q：收件人看不到我发的邮件？

1. 检查垃圾邮件箱
2. 确认发件人 IP 不在黑名单中
3. 配置 SPF/DKIM/DMARC 记录
4. 使用有声誉的第三方 SMTP 中继（如 QQ/163/Gmail）

### Q：GoPhish 显示连接成功但测试邮件没收到？

1. 检查 GoPhish 日志中是否有错误
2. 确认目标邮箱地址正确
3. 第三方 SMTP 的 From 地址必须等于邮箱账号

### Q：GoPhish 密码忘了怎么办？

```bash
# 查看 GoPhish 日志获取初始密码
journalctl -u gophish --no-pager | grep password
# 或直接删除数据库重置
rm /opt/gophish/gophish.db
# 重启后会生成新密码
```

---

## 敏感信息检查清单

部署完成后，请检查并清除以下敏感信息：

- [ ] GoPhish 初始密码（日志中）
- [ ] SMTP 授权码
- [ ] 数据库连接密码
- [ ] 服务器 SSH 密码
- [ ] API Key
- [ ] 目标邮箱地址列表
- [ ] 邮件模板中涉及的敏感信息
