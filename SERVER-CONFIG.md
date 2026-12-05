# LYSOR OS 服务器配置指南（SERVER-CONFIG.md）

> 本文件是**所有需要你（项目所有者）自行配置的服务端项**的唯一清单。
> 放在公开仓根目录，随仓库同步。**私钥、种子、令牌一律不进入本仓库**
> （见 docs/REDACTION_LOG.md 红线 #2/#4），本文件只给**模板、公钥与流程**。
> 配置项按"系统内读取路径 / 服务端要求 / 你把值填到哪"三段式写。

---

## 0. 配置总览（改这一节即可上线的项）

| 配置项 | 系统读取位置 | 状态 | 你需要做的事 |
|---|---|---|---|
| 应用商店服务端 | `/etc/store.conf` → `base_url=` | 未配置（显示"软件库未配置"） | 见 §3 |
| 软件库下载源 | 同 `base_url`（/repo/ 路径约定） | 占位 | 见 §3.2 |
| OAuth 设备码授权服务 | `api.iqcl.cn`（通用 OAuth `/oauth/*`）+ 构建期 `LYSOR_OAUTH_CLIENT_ID` 的 `app_...` | 客户端已实现、应用待注册 | 见 §4 |
| 系统更新服务器 | `/etc/update.conf` → `server=` | 协议已定、静态站待搭 | 见 §8 |
| 危险操作上报 | GitHub Issues（token 仅环境变量） | 主机侧脚本就绪；内核直连待 TLS | 见 §9 |
| 浏览器 TLS 证书 | `/etc/tls/`（M8 内核 TLS 客户端已闭环；证书加载待浏览器联调） | 已实现 | 见 §5 |
| 开发者签名公钥 | 内核内嵌证书（slot 0 / slot 1） | 已内置开发轨 | 见 §1 |
| MODE=4 远程安装 | cfg `REMOTE_IP`/`REMOTE_PORT`（仅 MODE=4 解析） | 当前串口控制台；未来网络中继待定 | 见 §10 |
| 域名重定向 | Cloudflare 规则（rainyun.iqcl.de5.net → www.iqcl.de5.net/rainyun） | 用户已配 | 见 §6 |

---

## 1. 验签密钥体系（签名服务端 / 开发者公钥登记）

### 1.1 双轨算法与当前内置证书（公开信息，可进仓库）

- **国密轨**：SM2（GB/T 32918），证书 `<dev-id>`（slot 0）。
- **现代轨**：Ed25519（RFC 8032），证书 `<dev-id>`（slot 1）。
- 内核验证逻辑（fail-closed）：密码组件按内置证书表比对；
  无匹配证书 / 算法非法 / 验签失败 → 一律拒绝（Unsigned/Bad 三态见
  docs/SIGNING_GUIDE.md）。

### 1.2 Ed25519 开发轨公钥（已内置内核，属公开密钥）

```
内核证书内的公开公钥（非私钥、非种子）：2278f7387e5643945ea3d35c810b4c1b3a4df8dbd039d803102294dcd7168818
```

- **种子（私钥材料）只保存在你的离线签名服务器**，绝不进本仓库。
- 系统内签名/验签工具链：`tools/ed25519.py`（纯 python，RFC 8032）、
  `tools/sign_lyx.py`、`tools/sign_lyap.py`；用法见 docs/SIGNING_GUIDE.md §4。

### 1.3 你（服务端）要做的

1. 在离线机生成开发种子：`python tools/ed25519.py gen > <seed-file>`
   （换种子必须同步更新内核证书与已发布包签名）。
2. 派生公钥：`python -c "import sys;sys.path.insert(0,'tools');import ed25519;print(ed25519.public_key(open(r'<seed-file>','rb').read()).hex())"`。
3. 把公钥更新进 slot 1 证书（`<dev-id>`，key[..32]），重建内核。
4. 生产签名一律走离线签名服务器：签 .lyx → `python tools/sign_lyx.py in.lyx out.sig.lyx <seed> 1`；
   签 .lyap → `python tools/sign_lyap.py ...`（参数见 SIGNING_GUIDE）。
5. **吊销**：在对应证书槽位置 `revoked=true` 后重建发布（内核拒绝旧包）。

> 注意：内核证书里 `key[..32]` 放的是**公钥**（不是种子）。把种子误放进
> key 数组会导致验签恒失败（本仓库已修正过该问题，见 REDACTION_LOG）。

---

## 2. 应用安装与签名门（系统内既有，无需服务端）

- 安装门三态：`Valid`（验签通过）/ `Unsigned`（无签名区，默认拒绝）/
  `Bad`（签名无效，强制拒绝）。UI 可显式放行 Unsigned（测试用），执行路径仍拒。
- 已装应用登记 `/etc/apps.conf`；系统预装原生应用示范：`install_ex_selftest`
  （签名）+ 玩机技巧 `play-tips`（Ed25519 签 `.lyx` 内嵌内核镜像，开机装载，
  冒烟断言 `play-tips PROCESS started` → `exit(0x54)`）。
- 开发者判级：`auth_is_developer()`（本地 `LYSDEV2` 证书验签 + 账户匹配，见 §4；不再看 `userinfo.is_dev`）。

---

## 3. 应用商店与软件库（**待你搭建，本仓库只留配置位**）

### 3.1 系统内配置位（已实现）

- 运行时配置：`/etc/store.conf`，格式：
  ```
  base_url = https://你的商店域名/   ← 启用商店；缺省或空行 = 商店显示"软件库未配置"
  ```
- 商店 UI（Store 应用）：已安装列表 + signed 徽标 + 安装指引。
- 配置文档：docs/DEVELOPER_GUIDE.md §5.2（公开仓已同步）。

### 3.2 软件库下载源（占位 → 你提供地址后替换）

```
占位地址：<软件库根 URL，等你搭建后提供，替换这一行>
```

**服务端最小要求**（商店按此约定拉包）：
- 目录约定：`<base_url>/repo/<app_id>/<version>/` 存放
  `app.lyap`（或 `app.lyx`）+ `manifest.json`。
- `manifest.json` 最小字段：
  ```json
  {
    "app_id": "com.iqcl.demo",
    "name": "示例应用",
    "version": "1.0.0",
    "algo": 1,
    "sig_hex": "<签名 hex，ED25519>",
    "pub_hex": "<公钥 hex>",
    "size": 12345
  }
  ```
- 商店客户端流程：拉 manifest → 校验签名 → 下载包 → 安装门验签 → 登记 /etc/apps.conf。
- 你提供地址后：把 URL 填入 3.1 的 `base_url`（系统内 `/etc/store.conf`），并同步
  更新本文件 3.2 的占位。

### 3.3 应用发布流程（服务端侧）

1. 离线机签好 `app.lyap`（§1.3）。
2. 上传到 `<base_url>/repo/<app_id>/<version>/` + manifest。
3. 系统内商店拉取即完成"发布"；**没有中心审核节点**（社区陪审团机制为
   OAuth2 生态的一部分，见内部接口设计记录）。

---

## 4. OAuth 设备码授权服务（api.iqcl.cn 通用 OAuth，待你注册应用）

系统内已有：设备码/轮询/userinfo 会话（内核内建）。LYSOR OS 是独立项目，只走**通用
OAuth**（`/oauth/*`），不使用皮肤站游戏会话 OAuth。客户端是 **public 客户端**：
不生成、不保存、不发送 `client_secret`。

客户端 AppID 必须是从控制台注册得到的 `app_...`，读取优先级：

1. 构建时环境变量 `LYSOR_OAUTH_CLIENT_ID=app_...`（编译进镜像，唯一权威）
2. `/etc/oauth.conf`：`client_id=app_...`（仅在镜像未内置时兜底；内置值存在时盘上文件被忽略）
3. 两者都没有 → 登录 fail-closed，登录屏提示“OAuth 应用未配置”。

内置优先是刻意的：`/etc/oauth.conf` 可写，把 AppID 降成兜底后，替换盘上文件无法改变客户端身份。

**应用注册参数**（在 `https://www.iqcl.cn/api-center/console/#/oauth` 注册）：

| 项 | 值 |
|---|---|
| 应用名 | `LYSOR OS` |
| 类型 | public（公共客户端） |
| 授权方式 | 设备码流（RFC 8628） |
| 回调地址 | 不需要 |
| PKCE | 不需要（仅授权码流使用） |
| scope | `basic:id`、`basic:username`、`basic:level` |
| 需要回传 | `app_...` AppID（**不是** secret） |

**服务端端点**：

| 端点 | 方法 / 入参 | 返回 |
|---|---|---|
| `https://api.iqcl.cn/oauth/device` | POST JSON：`{"clientId":"app_...","scope":"basic:id basic:username basic:level"}` | 200：`device_code`、`user_code`、`verification_uri`、`verification_uri_complete`、`interval`（5）、`expires_in`（600） |
| `https://api.iqcl.cn/oauth/token` | POST form：`grant_type=device_code`、`client_id`、`device_code`（无 secret） | 200：`access_token`、`token_type=Bearer`、`expires_in`、`refresh_token`、`scope`；400：`authorization_pending` / `slow_down` / `expired_token` / `access_denied` / `invalid_grant` |
| `https://api.iqcl.cn/oauth/token` | POST form：`grant_type=refresh_token`、`client_id`、`refresh_token`（无 secret） | 同上；旧 refresh 轮换作废 |
| `https://api.iqcl.cn/oauth/userinfo` | GET，`Authorization: Bearer <access_token>` | 200：`{active:true}` + `id`、`username`、`level`（账户等级）、`lux` |

用户在 `https://www.iqcl.cn/oauth/` 输入 `user_code` 完成授权。`verification_uri` 必须以 `https://www.iqcl.cn/oauth/` 开头（可带 query），否则客户端 fail-closed；未做对端认证时，设备码响应可被替换成钓鱼页或攻击者会话，属于高危。

安全要求：
- `expires_in` 固定 600s；access 24h、refresh 30d，每次刷新轮换；
- `client_secret` **永不下发**；public 客户端携带 secret 会 `401 invalid_client`，`client_credentials` 会 `400 unauthorized_client`；
- `/oauth/device` 只认 JSON `clientId`；表单 `client_id` 因服务端先 `request.json()` 读体会 400“缺少 client_id”；
- 默认限流 30 次/分钟/应用，超限 `429 rate_limit_exceeded`；
- 公网必须 443 + 对端认证（pin 证书/公钥或 CA 链），否则 bearer 令牌在链路上裸奔，签名救不了；
- 通用 `userinfo` **不签名**，也没有 `is_dev` / `dev_grade` / `dev_no`，只作展示；开发者身份只认本地 `LYSDEV2` 证书 + `/lysor/dev/status` / `/lysor/dev/crl` 验签，登录时用证书里的 `account` 与 OAuth `username` 比对；
- `level` 只是账户等级（每个账户都有），不得用于判开发者。
- 激活与用户证书响应必须签名（`ACTIVATION_ROOT`）：客户端当前不校验服务器证书链，不签就能伪造“已激活/已登录”。
- 商店目录的每个 JSON（`top.json` / `catalog/*.json` / `metadata/*.json`）必须带同名 `.sig`（64B Ed25519，`STORE_SIG`），条目 `digest` 绑定包 SHA-256；只验包签名不验目录，会把 A 应用替换成 B 的合法签名包。

---

## 5. 浏览器 TLS / HTTPS 证书（M8 已实现；证书加载待浏览器联调）

- **M8 状态**：内核 TLS 1.2 客户端已完成端到端闭环（ECDHE-RSA-AES128-GCM-SHA256，
  RSA-SHA256 验签 → PRF 派钥 → GCM 记录保护），冒烟验收 `tls: E2E OK bytes=175`
  已通过（服务器纯 python 权威实现对拍）。实现位于内核 TLS 客户端与 crypto 组件
  （rsa/sha256/aes），服务器参考实现 `tools/tls_server.py`。
- 证书存放：系统内 `/etc/tls/cert.pem` + `key.pem`（浏览器 HTTPS 联调阶段实现读取）。
- 服务端证书：`www.iqcl.cn` 用 Cloudflare Origin / 免费 CA 均可；浏览器内置
  LYSOR 根证书/固定钉扎，QEMU 内基础可用即可（用户已放权简化）。
- 生成自签（开发/内网测试）：
  ```sh
  openssl req -x509 -newkey rsa:2048 -nodes -keyout key.pem -out cert.pem -days 365 \
    -subj "/CN=iqcl.cn" -addext "subjectAltName=DNS:iqcl.cn,DNS:www.iqcl.cn"
  ```
- 系统侧已做：CSP 默认策略（§7）+ TLS 记录层 AEAD + 证书自身 RSA-SHA256 签名校验；
  **未做**证书链、主机名校验与 pin（`verify_cert_signature` 只验证书自签，不等于对端可信）。
- 下一步（浏览器子系统，见内部接口设计记录）：webview + 类 Chrome 浏览器；
  本机 OAuth2 代理的内部约定不对外公开。

---

## 6. 域名与 Cloudflare（已完成 / 无需再动）

- `iqcl.cn` 已购，用于项目部署。
- 重定向规则：`rainyun.iqcl.de5.net` → `www.iqcl.de5.net/rainyun`（用户已配）。
- Cloudflare Workers 静态→动态自动切换为后续规划（见内部接口设计记录），
  当前不在服务端配置清单内。
- **不推荐也不使用 Oracle Cloud（OCI）任何产品**（用户明确要求）。

---

## 7. 浏览器内容安全策略（CSP，系统默认策略）

浏览器渲染远程/本地页面时应用默认 CSP（白名单优先）：

```
default-src 'none';
script-src 'self';
style-src 'self' 'unsafe-inline';
img-src 'self' data:;
connect-src 'self' https://www.iqcl.cn;
frame-ancestors 'none'
```

- 本地 `ly://` 页面与商店包页面自动授予 `'self'`；远程 HTTP 页面降级执行
  （无 JS，仅文档渲染）直到 TLS 上线。
- 详情与实现状态见 docs/BROWSER_PLAN.md（M6 CSP 里程碑）。

---

## 8. 系统更新服务器（静态站 + 可选清单接口）

- 客户端配置：`/etc/update.conf` → `server=https://update.iqcl.cn`；换服务器地址只改这一行，
  不用重编内核；`channel` / `min_version` 首启自动生成。
- **形态 A（手动下载）**：静态托管 `/pkg/<name>.lyupd`，手动下载后 `upd verify` 自己验签；
  系统内自动更新不走这条，固定请求清单端点。
- **形态 B（清单 + 下载，可做灰度/公告）**：`GET /api/v1/update/manifest?channel=stable&current=<code>`
  返回定长 JSON：`version`（整数）、`kind`（0=内核包 / 1=整盘介质 / 2=文件补丁）、`size`、整包
  `sha256`、`url`（必须以 `/` 开头的本站路径）、`notes`、`mandatory`。客户端只信任包内被签名覆盖的
  `version` 和 `sha256(payload)`，清单只作指路 + 公告；无新版本仍返回 200 且 `version` 等于
  `current`，**不要用 204**。
- 签名：离线签名机保存 Ed25519 seed，**不进仓库、不上服务器**；包格式与上生产换钥步骤见
  更新协议文档与签名指南。

## 9. 危险操作上报（GitHub Issues）

- 系统内审计已落盘 `/var/log/audit.log`（只追加不覆盖）；主机侧 `tools/danger_report.py`
  把危险类别聚合成一条 issue，默认 dry run 不联网写。
- **你要准备**：仓库开启 Issues；一枚细粒度 PAT，权限**只勾 `issues:write`**，只从环境变量
  `GITHUB_TOKEN` 读取，不落盘、不进仓库、不写进镜像。
- 命令：
  ```powershell
  python tools/danger_report.py --log audit.log --repo <你的仓库>            # dry run
  $env:GITHUB_TOKEN="github_pat_..."
  python tools/danger_report.py --log audit.log --repo <你的仓库> --send --host <机器标签>
  ```
- 红线：issue 正文不写口令、票据、密钥（`what` 只记操作对象路径/命令名）；脚本不提供
  清理审计或按时间删日志的入口。
- **内核内自动直连未做**：前置条件按顺序为 修 SM2 自测失败 → crypto 加载 → TLS 自测通 →
  在内核加 `lyrep` 服务。在此之前：挂盘或串口 `cat /var/log/audit.log`，取出文本喂给脚本。

## 10. MODE=4 远程安装（当前串口控制台；未来网络中继待定）

- 当前 MODE=4 走 COM1 串口控制台：同意/选盘/命令全部经串口字节流收发；**安装器不发起
  网络连接**。
- cfg 里 `REMOTE_IP` / `REMOTE_PORT` 仅在 MODE=4 上屏显示；本地图形 / 本地 TUI / 无人值守
  模式**不解析这两行**，填了无效——防止安装包被改后在本地模式指向恶意地址。
- 未来若做"网络远程装机"：需要一台 TCP 监听 / 串口转以太网中继转发字节流到配置的
  `REMOTE_IP:REMOTE_PORT`；中继鉴权、帧格式、TLS 通道待内核网络栈与 TLS 客户端联调后定。
- 同意页在串口模式同样强制：必须收到 `Y` 才继续，无跳过开关。

## 11. 配置核对清单（上线前逐项打勾）

- [ ] §1：离线签名服务器就位，开发种子与内核证书公钥一致
- [ ] §3：软件库服务器搭建，`base_url` 填入系统 `/etc/store.conf` 并替换 §3.2 占位
- [ ] §4：注册 `public` 应用拿到 `app_...`，以构建变量 `LYSOR_OAUTH_CLIENT_ID` 注入镜像
      （`/etc/oauth.conf` 只作兜底）；通用 OAuth
      `/oauth/device`、`/oauth/token`（无 secret）、`/oauth/userinfo` 联通；开发者由本地 `LYSDEV2` 证书判定
- [ ] §5：TLS 证书就绪（服务端 + 系统 /etc/tls 浏览器联调），CSP 默认策略生效
  （M8 内核 TLS 客户端 E2E 已通过，见 docs/BROWSER_PLAN.md）
- [ ] §8：更新静态站/清单接口就位，`.lyupd` 由离线签名机签发；上生产前完成换钥
- [ ] §9：Issues 开启，`issues:write` 细粒度 token 走环境变量；取日志链路可用
- [ ] §6：域名/重定向确认（已配）
- [ ] 本文件 §3.2 占位替换为真实软件库地址后同步回公开仓
