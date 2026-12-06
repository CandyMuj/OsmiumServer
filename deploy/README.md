# Osmium 部署指南

本目录提供**两种 Docker Compose 部署方式**,按需二选一,两套文件互相独立、勿混用:

| 方式 | 编排文件 | 环境变量模板 | 适用场景 |
|---|---|---|---|
| **完整私有部署** | `compose.private.yaml` | `.env.private.example` | 自建主服务端 + 中继节点的一体化部署,自有域名与证书,完全自主可控 |
| **官方社区中继** | `compose.community.yaml` | `.env.community.example` | 仅部署中继节点,接入官方 Osmium 社区,主服务端由官方运营 |

> **为什么需要域名与受信任证书?** 客户端证书校验均走系统信任库:Android(Flutter)只信任系统 CA,未 root 设备无法信任自签证书;域名 + Let's Encrypt 免费证书则全平台可用、自动续期。两种方式的中继用户端口均为 HTTPS,都需要受信任证书(官方社区中继的证书 SAN 须匹配登记的域名或公网 IPv4)。
>
> **同机部署也绕不开**:即便主服务端与中继在同一台服务器,服务端↔中继链路可以打补丁内网直连,但客户端侧的证书校验依旧存在,补丁解决不了客户端信任问题,反而多余。
>
> 各端自签支持详情见下文[关于证书与客户端](#关于证书与客户端)。

## 完整私有部署(方式一)

**主服务端 + 中继节点**的一体化 Docker Compose 部署,与官方社区模式完全一致的标准流程:使用自有域名与受信任证书对外提供服务。

### 目录结构

```
deploy/
├── README.md              本文档
├── compose.private.yaml   完整私有部署编排: osmium-server + osmium-relay(方式一)
├── compose.community.yaml 官方社区中继编排: 仅 osmium-relay(方式二)
├── .env.private.example   完整私有部署环境变量模板(方式一)
├── .env.community.example 官方社区中继环境变量模板(方式二)
├── Dockerfile.server      主服务端镜像(构建上下文 = 仓库根目录)
├── Dockerfile.relay       中继节点镜像(两种方式共用)
├── templates/             运行时数据模板(首次部署复制为 data/)
│   ├── certs/             证书占位(空)
│   ├── server-data/geo/   GeoIP 占位(空)
│   │   └── control-origin.json   中继控制通道入口模板(仅方式一)
│   └── relay-data/node.json   节点配置模板(两种方式共用)
└── data/                  实际运行时数据(整个目录不纳入版本控制)
    ├── certs/             证书 fullchain.pem、privkey.pem
    ├── server-data/       osmium.db、geo/*.mmdb、control-origin.json(仅方式一)
    └── relay-data/        node.json、节点凭证等
```

> 部署时按所选方式复制 `compose.yaml` 与 `.env`(见各方式第 1 步),两个文件均为运行时文件,不入版本控制。

### 架构与网络

```
浏览器/客户端  ──https://域名:443──►    osmium-server(主服务端)
浏览器/客户端  ──https://域名:49382──►  贡献者门户(创建/管理节点)
中继          ──wss://域名:443──►     osmium-server(经公网,地址由 control-origin.json 下发)
客户端        ──wss://节点IP:49383──► osmium-relay(数据中转)
```

- 中继与主服务端同机部署时,中继同样经公网连接主服务端(节点来源 IP 必须等于登记的公网 IPv4,这是服务端的安全校验,与部署位置无关)
- 对外端口清单与防火墙放行规则见[前置条件](#前置条件)

### 前置条件

- Linux 服务器,公网 IPv4,Docker Engine + Docker Compose v2
- **一个域名**,解析到服务器公网 IPv4(仅 DNS 解析,移除 AAAA 记录)
- **域名证书**(推荐 Let's Encrypt 免费证书,自动续期)
- 可访问互联网(构建镜像需拉取 npm 依赖;节点测速需访问内置探针端点)
- 防火墙/安全组按以下清单放行(端口值均取自 .env 的「端口与绑定」一节):

| 端口 | 所属服务 | 方向 | 规则 | 说明 |
|---|---|---|---|---|
| `SERVER_PORT`(默认 443) | 主服务端(`osmium-server`) | 入站 | 公网放行 | 主服务端 HTTPS(客户端信令) |
| `PORTAL_PORT`(默认 49382) | 主服务端(`osmium-server`) | 入站 | 公网放行 | 贡献者门户(创建/管理节点) |
| `ADMIN_PORT`(默认 49384) | 主服务端(`osmium-server`) | 入站 | 仅宿主机回环 | 管理后台,建议不对公网开放 |
| `RELAY_USER_PORT`(默认 49383) | 中继节点(`osmium-relay`) | 入站 | 公网放行 | 中继用户端口(客户端数据中转) |
| `managementPort`(默认 49382,见 `node.json`) | 中继节点(`osmium-relay`) | — | 不开放 | 中继管理端口,仅在**中继容器内** 127.0.0.1 监听,不映射宿主机;与门户的 `PORTAL_PORT` 互不冲突,用 `docker exec` 访问 |

> 以上端口均为 **TCP**,无需放行 UDP。

### 部署步骤

> 除第 5 步外,以下命令均在**仓库根目录**执行;compose 命令均在 `deploy/` 目录执行。

#### 第 1 步:复制编排文件并配置 `.env`

```bash
cp deploy/compose.private.yaml deploy/compose.yaml   # 编排文件复制为默认文件名(compose.yaml 不入版本控制)
cp deploy/.env.private.example deploy/.env           # 模板复制为实际配置文件(.env 不入版本控制)
```

必改三项,其余按需:

```bash
# 生成 96 位十六进制密钥,粘贴到 deploy/.env 的 APP_SECRET=
openssl rand -hex 48
```

- `DOMAIN`:你的域名(证书 SAN 须包含该域名),如 `osmium.example.com`
- `GEETEST_CAPTCHA_ID` / `GEETEST_CAPTCHA_KEY`:门户登录/注册必需的极验人机验证(geetest.com 免费申请);未配置时登录接口返回 503、登录按钮不可用
- 端口:所有端口集中在 .env 的「端口与绑定」一节(默认 443/49382/49383),仅控制宿主机映射,容器内端口保持默认不动
- 注册策略:门户默认关闭网页注册;推荐用仓库自带的本地预置工具创建账号,跳过注册环节(见第 7 步),如确需网页注册,开启 `OSMIUM_REGISTRATION_ENABLED=true`(见[配置参数说明](#配置参数说明));两种方式登录均需已配置极验(见上方必改项)

#### 第 2 步:初始化数据目录

```bash
cp -r deploy/templates deploy/data
chmod 700 deploy/data   # 目录内含证书、节点凭证与数据库,仅限当前用户访问(不影响容器内挂载)
chown -R 1000:1000 deploy/data/relay-data
```

#### 第 3 步:准备域名证书

用 certbot(或其他工具)为 `DOMAIN` 签发证书,并将证书链与私钥放入部署目录:

```bash
# 示例: certbot 签发
certbot certonly --standalone -d osmium.example.com

# 复制到部署目录
cp /etc/letsencrypt/live/osmium.example.com/fullchain.pem deploy/data/certs/
cp /etc/letsencrypt/live/osmium.example.com/privkey.pem deploy/data/certs/
chmod 644 deploy/data/certs/*.pem   # 中继容器以非 root 运行,证书与私钥须容器内可读
```

主服务端、门户、中继用户端口共用同一张证书(SAN 含 `DOMAIN` 即可)。注意:主服务端与门户在启动时读取证书,续签后需重启容器生效(`docker compose restart`);中继侧每 60 秒自动重载,无需重启。

#### 第 4 步:下载 GeoIP 数据库

从 [db-ip.com](https://db-ip.com/db/download/ip-to-city-lite) 免费下载 Lite 版 **City** 与 **ASN** 两个数据库(官网页面提供许可条款、校验和与历史版本)。下方为**直链**(解压后共约 130MB,不宜入仓;链接按月版本化,更新时替换月份即可):

```bash
curl -O https://download.db-ip.com/free/dbip-city-lite-2026-12.mmdb.gz
curl -O https://download.db-ip.com/free/dbip-asn-lite-2026-12.mmdb.gz
gunzip -f dbip-city-lite-2026-12.mmdb.gz && mv dbip-city-lite-2026-12.mmdb deploy/data/server-data/geo/dbip-city-lite.mmdb
gunzip -f dbip-asn-lite-2026-12.mmdb.gz && mv dbip-asn-lite-2026-12.mmdb deploy/data/server-data/geo/dbip-asn-lite.mmdb
```

#### 第 5 步:配置中继控制通道入口

编辑 `deploy/data/server-data/control-origin.json`,把 `address` 改为**服务器公网 IPv4**(内网地址会被服务端拒绝):

```json
{ "address": "203.0.113.10", "port": 443, "ca": "" }
```

`ca` 留空即可(证书为标准受信任证书)。

#### 第 6 步:启动主服务端

```bash
cd deploy
docker compose up -d --build osmium-server
docker compose logs -f osmium-server
```

#### 第 7 步:登录门户并创建节点

1. 私有部署默认关闭网页注册,推荐用仓库自带工具在本地预置门户账号,跳过注册环节(无需开启注册开关与邮件配置;登录仍需极验,见第 1 步必改项):

   ```bash
   docker exec -i osmium-server node src/provision-local.mjs contributor <<'EOF'
   {"email":"admin@example.com","password":"你的密码至少12位"}
   EOF
   ```

   输出 `account.id` 即创建成功。也可在第 1 步开启 `OSMIUM_REGISTRATION_ENABLED=true` 走网页注册(需配置 Turnstile 密钥)。
2. 浏览器打开 `https://<域名>:49382`,用邮箱 + 密码登录
3. 进入「我的节点」→「创建节点」,填写:节点名称、公网 IPv4(服务器公网 IP)、管理端口 `49382`、用户端口 `49383`(保持默认;宿主机映射由 .env 的 `RELAY_USER_PORT` 控制)、最高上行/下行带宽
4. 创建成功后立即点击「复制节点配置」,把其中的 `id` 与 `password` 填入 `deploy/data/relay-data/node.json`,`ip`、端口与门户登记保持一致

#### 第 8 步:启动中继

```bash
docker compose up -d osmium-relay
docker compose logs -f osmium-relay
```

日志出现 `Public endpoint verified` 即注册与公网验证通过。

#### 第 9 步:验证

```bash
# 主服务端健康检查(输出 200 即正常;容器内 443 为 HTTPS,故本地探针关闭证书校验)
docker exec osmium-server node -e "const h=require('node:https');h.get({host:'127.0.0.1',port:443,path:'/health',rejectUnauthorized:false},r=>{console.log(r.statusCode)})"

# 中继健康检查(输出 204 即正常;镜像内未安装 curl)
docker exec osmium-relay node -e "fetch('http://127.0.0.1:49382/health').then(r => console.log(r.status))"
```

门户「我的节点」中节点状态显示「可用」即部署完成。compose 已为两个服务内置健康检查,`docker compose ps` 的 STATUS 列可实时查看(healthy/unhealthy)。

### 配置参数说明

#### `.env` 参数(仅需调整的配置项)

| 参数 | 默认值 | 说明 |
|---|---|---|
| `DOMAIN` | 必改 | 服务器域名,证书 SAN 须包含;`PUBLIC_ORIGIN`、`RELAY_MAIN_ORIGIN`、门户地址均由它拼出 |
| `APP_SECRET` | 必改 | 至少 32 位随机字符;账户会话、节点鉴权、路由签发均依赖它,泄露需更换 |
| `GEETEST_CAPTCHA_ID` / `GEETEST_CAPTCHA_KEY` | 必改 | 门户登录/注册必需的极验人机验证(geetest.com 免费申请);未配置时登录接口返回 503、登录按钮不可用 |
| `SERVER_PORT` | `443` | 主服务端 HTTPS 端口(宿主机侧;容器内固定 443);`PUBLIC_ORIGIN`、`RELAY_MAIN_ORIGIN` 由它拼出,改端口只改这一处 |
| `PORTAL_PORT` | `49382` | 贡献者门户端口(宿主机侧;门户应用固定监听容器内 49382) |
| `RELAY_USER_PORT` | `49383` | 中继用户端口(宿主机侧;容器内固定 49383,`node.json` 的 `userPort` 保持默认即可) |
| `ADMIN_PORT` | `49384` | 管理后台端口(宿主机侧;容器内固定 49384) |
| `ADMIN_BIND` | `127.0.0.1` | 管理后台绑定地址:默认仅宿主机回环可访问,外部不可达;确需公网访问时改为 `0.0.0.0` |
| `OSMIUM_REGISTRATION_ENABLED` | 注释(默认关) | 开启后门户允许网页注册新账号;本地预置账号(见部署步骤第 7 步)不受此开关影响 |
| `OSMIUM_EMAIL_VERIFICATION_ENABLED` | 注释(默认开) | 设为 `false` 可跳过注册邮箱验证,免配 SMTP |
| `CONTRIBUTOR_TURNSTILE_SITE_KEY` / `CONTRIBUTOR_TURNSTILE_SECRET_KEY` | 注释 | 创建节点的人机验证(与极验二选一,Cloudflare 免费申请);已配极验时无需配置 |
| `SMTP_HOST` / `SMTP_PORT` / `SMTP_USER` / `SMTP_PASS` / `SMTP_FROM_NAME` | 注释 | 邮箱验证开启时必需 |
| `RELAY_SPEED_PROBES` | 内置 2 个真实端点 | 节点测速探针(必填,1~16 个公网 HTTPS 地址)。已内置清华 TUNA 镜像(国内)+ jsDelivr(全球),可自行增删 |

#### compose.yaml 内置环境变量(由 compose.private.yaml 复制而来,固定值,无需调整)

| 变量 | 值 | 说明 |
|---|---|---|
| `PORT` | `443` | 主服务端容器内监听端口,由 `Dockerfile.server` 内置,不随 .env 变化 |
| `PUBLIC_ORIGIN` | `https://<DOMAIN>:<SERVER_PORT>` | 主服务端入口地址,由插值拼出 |
| `CONTRIBUTOR_ORIGIN` | `https://<DOMAIN>:<PORTAL_PORT>` | 门户访问地址(门户应用固定监听容器内 49382) |
| `CONTRIBUTOR_HOST` | `0.0.0.0` | 门户监听地址(容器内) |
| `ADMIN_HOST` | `0.0.0.0` | 管理后台容器内监听地址(对外可达性由宿主机绑定的 `ADMIN_BIND` 控制) |
| `ADMIN_PORT` | `49384` | 管理后台容器内监听端口(固定,不随 .env 变化) |
| `ADMIN_TLS_CERT` / `ADMIN_TLS_KEY` | `/app/certs/*.pem` | 管理后台证书(容器内路径;与主站共用同一张证书) |
| `ADMIN_ORIGIN` | `https://127.0.0.1:49384` | 管理后台自身引用地址(回环访问;若 `ADMIN_BIND` 改公网开放,改为 `https://<DOMAIN>:<ADMIN_PORT>`) |
| `REDIS_ENABLED` | `false` | 单机内存缓存模式 |
| `MAIN_TLS_CERT` / `MAIN_TLS_KEY` | `/app/certs/*.pem` | 主服务端证书(容器内路径) |
| `CONTRIBUTOR_TLS_CERT` / `CONTRIBUTOR_TLS_KEY` | `/app/certs/*.pem` | 门户证书(容器内路径) |
| `RELAY_CONTROL_ORIGIN_FILE` | `/app/data/control-origin.json` | 中继控制通道入口文件(容器内路径) |
| `RELAY_GEO_CITY_DB` / `RELAY_GEO_ASN_DB` | `/app/data/geo/dbip-*.mmdb` | GeoIP 容器内路径(文件放入 `data/server-data/geo/`) |
| `RELAY_MAIN_ORIGIN` | `https://<DOMAIN>:<SERVER_PORT>` | 中继连接主服务端地址,由插值拼出 |
| `RELAY_CONFIG_FILE` | `/app/data/node.json` | 节点配置文件(容器内路径) |
| `RELAY_TLS_CERT` / `RELAY_TLS_KEY` | `/app/certs/*.pem` | 中继用户端口证书(容器内路径) |
| `SQLITE_DB_PATH` | `/app/data/osmium.db` | 由 `Dockerfile.server` 内置,未在 compose 重复定义 |
| `RELAY_DATA_DIR` | `/app/data` | 由 `Dockerfile.relay` 内置,未在 compose 重复定义 |

#### compose.yaml 端口映射

| 映射 | 状态 | 说明 |
|---|---|---|
| `"${SERVER_PORT}:443"` | 开放 | 主服务端 HTTPS,宿主机端口取自 .env 的 `SERVER_PORT`,容器内固定 443 |
| `"${PORTAL_PORT}:49382"` | 开放 | 贡献者门户(容器内固定 49382) |
| `"${RELAY_USER_PORT}:49383"` | 开放 | 中继用户端口,宿主机端口取自 .env,容器内固定 49383(与 `node.json` 的 `userPort` 一致) |
| `"${ADMIN_BIND}:${ADMIN_PORT}:49384"` | 默认仅回环 | 管理后台:默认绑定 `127.0.0.1`,外部不可达;改 .env 的 `ADMIN_BIND=0.0.0.0` 即公网开放,无需动 compose |

> 中继管理端口未做映射:应用把管理服务绑定在容器内 `127.0.0.1`,宿主机映射无法生效,统一用 `docker exec` 访问。

#### `relay-data/node.json` 字段

| 字段 | 说明 |
|---|---|
| `id` | 节点唯一标识(UUID 格式),由门户「创建节点」生成,勿自行编造 |
| `name` | 节点名称,须与门户登记一致 |
| `ip` | 节点公网 IPv4,须与门户登记一致 |
| `hostname` / `ddns` | 使用域名时的替代字段(域名须解析到节点唯一公网 IPv4) |
| `managementPort` | 管理端口,仅在容器内 127.0.0.1 监听:本机健康检查(`/health`)与凭证轮换(`/control`,凭每次启动随机本地密钥);不对外,用 `docker exec` 访问 |
| `userPort` | 用户端口,保持默认 `49383`(容器内固定,与 compose 映射一致) |
| `password` | 64 位十六进制节点凭证,由门户生成,与 `id` 配套使用 |

#### `server-data/control-origin.json`

| 字段 | 说明 |
|---|---|
| `address` | 中继控制通道实际连接的服务器**公网 IPv4**(内网地址会被拒绝) |
| `port` | 控制通道端口,默认 `443` |
| `ca` | 留空按标准校验证书;自签时填完整证书链做固定 |

### 常见问题

- **门户显示错误码 CP-503 / 登录按钮灰色**:未配置极验人机验证,在 .env 填入 `GEETEST_CAPTCHA_ID` / `GEETEST_CAPTCHA_KEY` 后重启 osmium-server
- **门户没有注册入口**:默认关闭网页注册,用 `docker exec -i osmium-server node src/provision-local.mjs contributor` 本地预置账号后登录(见部署步骤第 7 步)
- **节点一直无法 verified**:核对 `node.json` 的 `id`/`password`/`ip` 与门户生成的一致,`userPort` 与 compose 映射一致;确认 `control-origin.json` 的 `address` 为服务器公网 IPv4
- **节点一直显示测速中**:检查服务器出站 443 可达性,确认 `RELAY_SPEED_PROBES` 端点可用
- **中继报权限错误**:执行 `chown -R 1000:1000 deploy/data/relay-data`
- **中继报 cannot read certs/privkey.pem(权限错误)**:执行 `chmod 644 deploy/data/certs/*.pem`,中继容器以非 root 运行,证书须可读
- **中继与主服务端同机但连不上**:中继经公网连接主服务端,确认服务器能访问自身公网 IP(hairpin),且防火墙放行回环
- **修改 .env 后不生效**:重新执行 `docker compose up -d` 使容器重建
- **数据备份**:停止容器后备份整个 `deploy/data/`(主服务端数据在 `server-data/`,中继配置与凭证在 `relay-data/`)
- **怎么访问管理后台/中继管理端口**:管理后台在宿主机本机访问 `https://127.0.0.1:<ADMIN_PORT>`(HTTPS,与主站共用证书;回环访问时证书不匹配 IP 属正常,忽略警告即可);中继管理端口未映射,用 `docker exec osmium-relay node -e "fetch('http://127.0.0.1:49382/health').then(r => console.log(r.status))"` 访问

## 官方社区中继(方式二)

仅部署 `osmium-relay` 一个服务,接入**官方 Osmium 社区**:主服务端与门户由官方运营(osmiumremote.org),节点创建、带宽与配额均在贡献平台管理,无需自建任何服务端组件。

> 原始官方部署文档: https://contrib.osmiumremote.org/deploy 。本节按仓库当前实现整理,与原始文档内容等价;官方文档覆盖 Node.js 与 Docker 两种运行方式,本节仅提供 Docker Compose 方式。

### 架构与网络

```
中继    ──wss://api.osmiumremote.org──►   官方主服务端(控制通道,地址由官方下发)
客户端  ──wss://节点IP:49383──►           osmium-relay(数据中转)
```

- 中继通过官方主服务端完成节点注册、公网验证与凭证轮换,控制通道地址由官方下发,无需(也不能)自行指定
- 中继用户端口为 HTTPS,证书 SAN 须匹配登记的域名或公网 IPv4,客户端按标准校验证书

### 前置条件

- Linux 服务器,公网 IPv4,Docker Engine + Docker Compose v2
- **一个域名或公网 IPv4**:域名仅 DNS 解析、移除 AAAA 记录,解析到节点唯一公网 IPv4(或直接登记公网 IPv4)
- **受信任 CA 签发的 TLS 证书**,SAN 须匹配登记的域名或公网 IPv4
- 已在 [Osmium 贡献平台](https://contrib.osmiumremote.org) 注册账号
- 可访问互联网(构建镜像需拉取 npm 依赖;节点需出站访问官方主服务端与测速地址)
- 防火墙/安全组:放行**用户端口**(默认 49383)入站;**管理端口严禁对公网开放**(仅在容器内 127.0.0.1 监听,不映射宿主机)

### 部署步骤

> 以下命令均在**仓库根目录**执行;compose 命令均在 `deploy/` 目录执行。

#### 第 1 步:在贡献平台创建节点

1. 登录 [Osmium 贡献平台](https://contrib.osmiumremote.org),进入「我的节点」
2. 点击「创建节点」,填写:节点名称、公网 IPv4(或域名/DDNS)、管理端口(如 `49382`)、用户端口(默认 `49383`)、最高上行/下行带宽
3. 创建成功后立即点击「复制节点配置」,妥善保存(含 `id` 与 `password`)

#### 第 2 步:复制编排文件并配置环境变量

```bash
cp deploy/compose.community.yaml deploy/compose.yaml   # 编排文件复制为默认文件名(compose.yaml 不入版本控制)
cp deploy/.env.community.example deploy/.env           # 模板复制为实际配置文件(.env 不入版本控制)
```

默认无需修改;用户端口与门户登记不一致时,调整 `RELAY_USER_PORT`(仅控制宿主机映射,容器内固定 49383)。

#### 第 3 步:初始化数据目录并写入节点配置

```bash
mkdir -p deploy/data/relay-data deploy/data/certs
cp deploy/templates/relay-data/node.json deploy/data/relay-data/node.json
chmod 700 deploy/data   # 目录内含证书与节点凭证,仅限当前用户访问(不影响容器内挂载)
chown -R 1000:1000 deploy/data/relay-data
```

编辑 `deploy/data/relay-data/node.json`,把第 1 步复制的节点配置填入:`id`、`password`,`ip`(或 `hostname`/`ddns`)、`managementPort`、`userPort` 与门户登记保持一致。字段说明见[完整私有部署](#完整私有部署方式一)的 `node.json` 字段表。

#### 第 4 步:准备 TLS 证书

证书 SAN 须匹配登记的域名或公网 IPv4,将证书链与私钥放入部署目录:

```bash
cp /path/to/fullchain.pem deploy/data/certs/
cp /path/to/privkey.pem deploy/data/certs/
chmod 644 deploy/data/certs/*.pem   # 中继容器以非 root 运行,证书与私钥须容器内可读
```

替换证书文件后无需重启,中继在新连接建立时自动读取新证书。

#### 第 5 步:启动中继

```bash
cd deploy
docker compose up -d --build osmium-relay
docker compose logs -f osmium-relay
```

日志出现 `Public endpoint verified` 即注册与公网验证通过。

#### 第 6 步:验证

```bash
# 中继健康检查(输出 204 即正常;镜像内未安装 curl;管理端口用门户登记值,如 49382)
docker exec osmium-relay node -e "fetch('http://127.0.0.1:49382/health').then(r => console.log(r.status))"
```

贡献平台「我的节点」中节点状态显示「可用」即部署完成。compose 已内置健康检查,`docker compose ps` 的 STATUS 列可实时查看(healthy/unhealthy)。

### 配置参数说明

#### `.env` 参数(仅需调整的配置项)

| 参数 | 默认值 | 说明 |
|---|---|---|
| `RELAY_USER_PORT` | `49383` | 中继用户端口(宿主机侧;容器内固定 49383,`node.json` 的 `userPort` 保持默认即可) |

#### compose.yaml 内置环境变量(由 compose.community.yaml 复制而来,固定值,无需调整)

| 变量 | 值 | 说明 |
|---|---|---|
| `RELAY_MAIN_ORIGIN` | `https://api.osmiumremote.org` | 官方社区主服务端接入地址(固定,勿改动) |
| `RELAY_CONFIG_FILE` | `/app/data/node.json` | 节点配置文件(容器内路径) |
| `RELAY_TLS_CERT` / `RELAY_TLS_KEY` | `/app/certs/*.pem` | 中继用户端口证书(容器内路径) |
| `RELAY_DATA_DIR` | `/app/data` | 由 `Dockerfile.relay` 内置,未在 compose 重复定义 |

#### compose.yaml 端口映射

| 映射 | 状态 | 说明 |
|---|---|---|
| `"${RELAY_USER_PORT}:49383"` | 开放 | 中继用户端口,宿主机端口取自 .env,容器内固定 49383(与 `node.json` 的 `userPort` 一致) |

> 中继管理端口未做映射:应用把管理服务绑定在容器内 `127.0.0.1`,宿主机映射无法生效,统一用 `docker exec` 访问。`node.json` 字段说明与完整私有部署一致,见上文表格。

### 常见问题

- **节点一直无法 verified**:核对 `node.json` 的 `id`/`password`/`ip` 与门户生成的一致;确认证书 SAN 匹配登记的域名或公网 IPv4;确认用户端口已放行,且节点出站公网 IPv4 与登记一致
- **节点一直显示测速中**:检查节点 DNS 解析与出站 HTTPS 可达性
- **中继报权限错误**:执行 `chown -R 1000:1000 deploy/data/relay-data`
- **中继报 cannot read certs/privkey.pem(权限错误)**:执行 `chmod 644 deploy/data/certs/*.pem`,中继容器以非 root 运行,证书须可读
- **修改 .env 后不生效**:重新执行 `docker compose up -d` 使容器重建
- **怎么访问中继管理端口**:未映射宿主机,用 `docker exec osmium-relay node -e "fetch('http://127.0.0.1:<管理端口>/health').then(r => console.log(r.status))"` 访问

## 通用说明

### 关于证书与客户端

各端对自签证书的支持情况(源码核实):

| 平台 | 自签 CA 导入 | 说明 |
|---|---|---|
| Windows 桌面端 | ✅ | 导入「受信任的根证书颁发机构」即可 |
| iOS / macOS | ✅ | 导入描述文件/钥匙串并开启信任 |
| Android | ❌ | Flutter(dart:io)只信任系统 CA,不读用户证书区,未 root 无法信任自签 |
| Web 网页端 | ✅ | 浏览器信任用户导入的 CA |

因此私人部署建议直接使用**域名 + Let's Encrypt 免费证书**(本指南默认方案),全平台可用、自动续期、零维护成本;自签证书仅在没有 Android 客户端时可行。P2P 直连走 WebRTC 指纹校验,与证书无关。

### 更新服务端代码

`deploy/` 部署产物随本仓库一起发布,`git pull` 拉取最新代码后重建镜像即可(`compose.yaml` 与 `.env` 为运行时文件,更新后无需改动;模板有变化时重新复制):

```bash
git pull
cd deploy && docker compose up -d --build
```
