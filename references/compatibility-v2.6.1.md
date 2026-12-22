# 兼容性说明:Python 版 × 1Panel v2.6.1

本文件记录 `1panel-cli`(Python 版)与 **1Panel v2.6.1 stable** 的接口核对结果,以及相对 v2.5.1 的接口变化、实测结论与已知差异。CLI 仍保留 v2.3.2 / 中间版本 / v2.2.x 的自动探测,连接旧面板时会回退到对应接口。

## 验证环境

| 项 | 值 |
|---|---|
| 面板版本 | v2.6.1(cn;`1panel-cli status` 实测 `v2.6.1 (cn)`) |
| 面板类型 | 本机安装,地址 `127.0.0.1:22477`(含安全入口) |
| 面板状态 | 任务开始前已安装 v2.6.1;本次未重复执行面板升级,仅完成技能/CLI 适配与实机核验 |
| CLI 实现 | Python 3.14,仅标准库;CLI 版本 `2.6.1`(兼容 Python 3.9+) |
| 内置 API 清单 | 由 1Panel `v2.6.1` tag 源码生成:`panel_cli/data/api-v2.6.1.json`(897 条路由,Swagger 收录 802 条) |
| 面板源码 | 随技能附带于 `source/`(1Panel v2.6.1 tag 完整源码,2172 个文件;下表路径均相对该目录) |
| 单元测试 | 143 个用例全部通过(`python3 -m unittest discover -s tests`) |

## v2.6.1 路由变化(相对 v2.5.1 tag 源码)

源码路由清单由 866 条变为 **897 条**,新增 31 条、移除 0 条:

| 变化 | 方法与路径 | 说明 |
|---|---|---|
| 新增 ×9 | `GET /hosts/network`、`POST /hosts/network/{address,address/del,routes,routes/del,routes/check,routes/check/batch}`、`GET /hosts/disks/dependencies`、`POST /hosts/users` | **主机网络管理**:查询网卡/地址/路由总览,增删接口地址与路由、路由可达性检查;分区依赖查询与主机关联用户列表 |
| 新增 ×9 | `POST /databases/pg/users/{search,update,del}`、`POST /databases/pg/users`、`POST /databases/pg/users/password{,/check,/save}`、`POST /databases/pg/grants{,/del}` | **PostgreSQL 用户与授权管理**:用户增删改查、密码修改/校验/本地保存、数据库授权与回收(配合 PostgreSQL 19 支持) |
| 新增 ×5 | `POST /websites/dns/record/{zones,search,update,del}`、`POST /websites/dns/record` | **网站 DNS 记录管理**:按 DNS 账号查询域名 zone、记录查询/创建/更新/删除 |
| 新增 ×3 | `POST /websites/favorite`、`POST /websites/sort/update`、`POST /websites/php/version/batch` | 网站收藏、自定义排序(全量 ID 顺序校验)、静态站/现有 PHP 站批量切换 PHP 版本 |
| 新增 ×1 | `POST /databases/users/password/check` | MySQL 用户密码校验(检查该用户关联的应用/数据库占用) |
| 新增 ×1 | `POST /files/share/resolve` | 文件分享目标路径解析(创建分享前确认目标路径) |
| 新增 ×1 | `GET /cronjobs/capabilities` | 定时任务能力查询(返回 `websiteSelectionVersion=2`) |
| 新增 ×1 | `POST /ai/ollama/model/description` | Ollama 模型描述更新(`OllamaModelName.description`,max=256) |
| 新增 ×1 | `POST /apps/sync/store` | 应用商店同步(接收节点按 `taskID` 校验后分发同步,支持多节点/离线商店) |
| 移除 ×0 | — | v2.5.1 的全部 866 条路由均保留 |

> 统计口径:9(主机网络 7 + 分区依赖/主机用户 2)+ 9(PostgreSQL)+ 5(网站 DNS)+ 3(网站收藏/排序/批量 PHP)+ 5(MySQL 密码校验、文件分享解析、定时任务能力、Ollama 描述、应用商店同步)= 31。
>
> Swagger 收录从 794 条增至 802 条;主机网络、主机用户等部分新路由已同步进 Swagger,PostgreSQL 用户/授权与网站 DNS 记录等路由暂未收录进 `swagger.json`(`api describe` 会提示以 `source/` 源码为准)。

新增的 xpack/企业版路由只在运行时 Swagger 中出现,不纳入内置开源清单;`api list` 会在当前面板 Swagger 可用时补充显示(本机 v2.6.1 运行时 Swagger 另补充 28 条路由)。

## 官方发行包核验

官方 v2.6.1 发行包与本机实机核验(2026-12-22)显示:**内置清单 897 条路由全部注册可用,无发行包/tag 差异**:

| 核验项 | 数量 | 说明 |
|---|---|---|
| 内置路由总数 | 897 | 与 v2.6.1 tag 源码完全一致 |
| 实调正常 | 877 | 业务响应 `code=200`×136、`code=400`×700(写路由发送畸形 JSON,在参数校验阶段失败)、`code=403`×3、`code=500`×37、`code=503`×1 |
| 跳过实调 | 20 | 已知副作用/特殊约束路由(清空日志、注销、重启、安装 redis-cli、同步状态等),均确认已在面板 Swagger 中注册 |
| 未注册(MISSING/HTML/OTHER/ERROR) | 0 | — |

说明:(1) v2.5.1 发行包曾缺失的 `POST /api/v2/ai/accounts/chat`(当时返回 `404 page not found`),在 v2.6.1 中已注册可用(畸形 JSON 实调返回 `400 参数错误: unexpected EOF`),但该路由仍未被 `swagger.json` 收录(`api describe` 会提示查源码)。(2) 其余 v2.5.1 路由全部保留且实测可用;除源码新增 31 条外,内置清单与 v2.6.1 发行包完全一致。

**CLI 的处理**:内置清单按 tag 源码收录 897 条(对齐全源);`catalog.py` 在调用未注册路由时返回明确错误,不会把 HTML 回退页误当成业务响应。

## 非路由变更审计(v2.5.1 → v2.6.1)

对 `agent/app/dto`、`agent/app/service`、`core/app/dto`、`core/app/service`、`core/middleware`、`agent/middleware` 全量 diff 后,与 CLI 现有命令相关的变更如下:

| 模块 | 变更 | CLI 影响 |
|---|---|---|
| 应用 `apps` | 安装/升级重构(`HandleAppInstall`、Compose 草稿保留、强制拉取、恢复 OpenResty/数据库列表);`AppInstalledSearch` 新增 `appStore`;`AppInstalledOperate` 新增 `trackClusterLifecycle`;`AppInstallInfo` 新增 `recoveryRequired/recoveryTaskID/restorePending`;`AppDTO` 新增 `clusterOnly`;`AppConfig` 新增 `currentTemplateUnavailable`;Redis 服务配置键使用 `PANEL_REDIS_ROOT_PASSWORD`;集群应用安装/启停生命周期跟踪 | 请求字段向后兼容;`apps list --installed`、`apps info/config` 实机通过;`apps info` 已同时兼容 `PANEL_DB_ROOT_PASSWORD` / `PANEL_REDIS_ROOT_PASSWORD`;`apps install --wait` 仍轮询 `logs/tasks/search` |
| 网站 `web` | 搜索 DTO 变化:`WebsiteSearch.orderBy` 移除 `favorite`、新增 `sort_order` 与 `runtimeType` 过滤;`WebsiteUpdate` 移除 `favorite`(改用 `POST /websites/favorite`);`WebsiteDomain` 新增 `allowFirewall`(默认 false,创建网站时可自动放行防火墙端口);`WebsiteHTTPSOp` 新增 `httpsRedirectPort`;HTTPS 响应新增 `globalRedirectPort/siteRedirectPort/redirectPortManaged`;`WebsiteRes` 新增 `sslDomainMismatch/sortOrder`;`WebsitePHPVersionReq` 新增 `createIndexFile`;新增网站收藏/排序/批量切换 PHP 与路径 Basic Auth 文件持久化修复;新建网站 `domains` 可带可选 `allowFirewall` | CLI 的 `web list/create/config/https/delete` 使用字段均保留且向后兼容;`web list` 固定 `orderBy=primary_domain` 不受 `favorite` 移除影响;`web` 创建/配置/HTTPS 状态/删除写流程实机通过 |
| 网站 DNS | 新增 `agent/router/ro_website_dns_record.go`、`agent/app/service/website_dns_record.go` 与 `request/website_dns_record.go`(5 条路由) | 暂无专用命令;可通过 `api list --filter websites/dns/record` / `api describe` 调用 |
| Nginx / 配置 | 新增自定义 HTTPS 跳转端口配置字段(`httpsRedirectCustomPort`);证书域名匹配校验;代理缓存批量清理与站点排序/端口冲突检查延续;`web` 配置保存逻辑未改变 | `web config` 读写/保存仍正常;`web https` 只读状态实机通过 |
| 数据库 `db` / PostgreSQL | 新增 PostgreSQL 用户/授权 9 条路由、PostgreSQL 19 支持;新增 MySQL `POST /databases/users/password/check`;MySQL 数据库名/用户名拒绝 `*`;`DatabaseOption` 新增 `clusterInstallID`;PostgreSQL 创建库可复用既有用户(`existingUser`) | CLI 仅提供 MySQL/MariaDB 专用命令,所用字段未变;`db list/users`、数据库创建/用户授权/删除实机通过(含清理);PostgreSQL 新接口通过 `api` 调用 |
| Redis `redis` | 无路由/DTO 变化 | `redis info/config` 实机通过 |
| 防火墙 `firewall` | 路由与 DTO 无变化;service 修复切换转发后端时对 nftables 链的检查;v2.4.0+ 统一规则接口与异步任务语义不变 | `firewall status/ipv6/list` 实机通过,探测仍走 `v240` 分支;写操作路径保持 v2.4.0 基线 |
| 登录/鉴权 | 登录接口未变(`auth/setting` + `auth/login`);`core/middleware/ip_limit.go` 新增 `LocalReqCheck`,对 `POST /core/settings/ssl/reload` 与内部同步路由使用本地请求标记/临时 secret 派生 token 校验;`settings/ssl/reload` 路由组加本地校验中间件;操作日志统一认证处理 | CLI 不调用 `settings/ssl/reload`(已在核验跳过清单);登录、`auth/current`、`settings/search/base` 实机通过 |
| 主机网络 | 新增持久化主机网络管理服务(`host_network*.go`、`network.go` 与 `utils/hostnetwork/*`),支持 netplan/networkd/NetworkManager/ifupdown 与路由可达性检查;新增主机用户列表、分区依赖查询 | 通过 `api` 调用;`api get hosts/network`、`api get hosts/disks/dependencies`、`api post hosts/users` 实机通过 |
| 定时任务 / 文件 / AI | 定时任务新增 `capabilities`、压缩格式(`compressType`)、网站分组选择 v2(`websiteSelectionVersion`/`websiteGroups`/`allWebsites`)、`skippedCount`;文件解压新增 `overwrite`(默认 true)、分享解析目标路径与 `confirmedTargetPath`;Ollama 模型描述、GPU RoCE/监控字段、Agent 模型批量更新与账户类型字段 | CLI 无专用命令,通过 `api` 调用;`api get cronjobs/capabilities` 实机通过 |
| 初始化 `init` | 本机 v2.6.1 的 `/opt/1panel/db` 仍为 `0700 root`,普通用户无法直接读取/`exists()` | 既有 `sudo -n cat` 复制快照逻辑继续适用;实测 `init` 成功生成 `.env`(密码未输出) |

## 防火墙接口(与 v2.4.0+ 基线一致)

v2.6.1 防火墙接口与 v2.4.0/v2.4.1/v2.4.2/v2.5.1 完全一致,CLI 的 `v240` 探测分支原样适用:

| 项 | v2.3.2 | v2.4.0+ / v2.6.1 |
|---|---|---|
| 探测依据 | 有 `GET /firewall/settings`,无规则备份接口 | `GET /hosts/firewall/rules/backups` 可用 |
| 规则删除 | `{"uuids": [...]}` | `{"targets": [{scope, instanceKey, observed}]}` |
| 清单字段 | `state` / `desired.uuid` | `isWhitelist` / `observed.protected` / `observed.instanceKey` |
| 分页 | `total/allTotal/managedTotal`,含 `refresh/states` | `total/allTotal`,移除 `refresh/states` |
| IPv6 开关 / 分族操作 | 无 | `POST /settings/ipv6`、`POST /family/operate` |
| Docker 端口守护 | 策略含 `description`;有 `docker/sync` | 策略移除 `description`,新增 `accept_sources/accept_all`;`docker/sync` 移除 |
| 端口转发 | `forceDelete` | 改为 `import`,规则可选 `family` |

v2.4.0+ 写操作均为异步任务,CLI 自动轮询 `/logs/tasks/search` 并汇报;删除前自动跳过 `isWhitelist=true` / `observed.protected=true` 的规则。

## API 清单全量核验(2026-12-22,本机 v2.6.1)

对 `panel_cli/data/api-v2.6.1.json` 的 897 条路由逐条向 v2.6.1 面板发起请求,核验「路由是否注册、方法是否正确」:

- **877 条实调正常**:业务响应 200×136、400×700(写路由发送畸形 JSON,在参数校验阶段失败)、403×3、500×37、503×1;
- **20 条跳过实调**:已知副作用/特殊约束路由(清空日志、注销、重启、安装 redis-cli、同步状态等),均确认已在面板 Swagger 中注册;
- **0 条异常**:无 404/HTML/其他注册异常;
- 结论:897/897 路由可用,内置清单与 v2.6.1 面板完全一致;
- 可重复执行:`python3 scripts/verify_api_routes.py --profile <p>`;本次报告:`/tmp/opencode/api-verify-v2.6.1.json`。

## 实测记录

### 2026-12-22,1Panel v2.6.1(cn,本机)

- **环境检查**:`init` 通过 `sudo -n cat` 读取 `0700 root` 的 DB 快照并生成 `.env`(密码未输出到终端);`doctor --force` 6/6 通过,基线显示 `v2.6.1`;重新登录成功。
- **会话**:`status` → `v2.6.1 (cn)`;`auth/current`、`settings/search/base` 正常。
- **应用**:`apps list --installed`(openresty/mysql/redis)、`apps info openresty`、`apps info mysql`(连接信息与 root 密码)、`apps config mysql`、`apps tags` 正常。
- **网站**:`web list`、`web create cli-v261-smoke.example.com --type static`、`web config`(读取 nginx 配置)、`web https`(只读状态)、`web delete` 正常;临时站点已删除,清理后网站数为 0。
- **数据库 / Redis**:`db list`、`db create`(含用户)、`db user add`/`del`、`db users`、`db delete --force`、`POST /databases/users/password/check` 正常;临时数据库与用户已清理(清理后均为 0);`redis info redis`、`redis config redis` 正常。
- **防火墙**:`firewall status`、`firewall ipv6 status`、`firewall list` 正常;后端 ufw(未运行)读取无异常,探测为 `v240`。
- **新接口**:
  - `api list --filter hosts/network`、`api describe GET hosts/network`、`api get hosts/network` 返回网卡/地址/路由与持久化能力;
  - `api get hosts/disks/dependencies`、`api post hosts/users --body '{}'`、`api get cronjobs/capabilities`(`websiteSelectionVersion=2`)正常;
  - `api describe POST databases/pg/users/search`、`api describe POST websites/dns/record/search` 返回 `sourcePath` 指向 v2.6.1 `source/` 对应路由文件;
  - `api list --filter websites/dns/record`、`api list --filter pg/users`、`api list --filter cronjobs/capabilities` 均能发现 v2.6.1 新路由;
  - 全量核验脚本确认 897 条路由全部注册可用。
- **单元测试**:143 个用例全部通过。

### 未在本机执行(说明)

| 项 | 原因 |
|---|---|
| 主机网络地址/路由写操作 | 会改动本机网络配置,仅核验只读总览、能力查询与路由注册 |
| PostgreSQL 用户/授权写流程 | 本机未安装 PostgreSQL 实例(仅读接口/路由注册已核验,POST 走参数校验失败路径) |
| 网站 DNS 记录管理 | 本机未配置 DNS 账号/zone(5 条路由已核验注册,POST 走参数校验失败路径) |
| 虚拟机创建/启停/快照 | 本机无 `/dev/kvm` 与 libvirt,沿用 v2.5.1 只读环境检测核验 |
| 防火墙规则/转发/Docker 守护写流程 | 本机 ufw 未运行、转发链与 Docker 守护未初始化,不改动现有网络;接口与 v2.4.0 基线零变化 |
| 应用安装/升级、HTTPS 证书申请、SPA 回退写入 | 避免长时间下载或改动现有业务站点;静态网站创建/读取配置/HTTPS 状态/删除写流程已实测并清理 |

## 与旧版本的兼容性

- v2.5.1:全部 866 条路由保留,新增 31 条 v2.6.1 路由在 v2.5.1 面板上不可用(调用会 404);CLI 现有专用命令不受影响,防火墙仍走 `v240` 分支,登录流程一致。
- v2.4.2 / v2.4.1 / v2.4.0:tag 路由集与 v2.6.1 存在上述增删,CLI 的 `v240` 防火墙探测与登录流程继续适用;CLI 未使用已移除或签名变化的旧接口。
- v2.3.2:仍走 `v231` 分支,删除提交 `uuids`,Docker 策略保留 `description`,规则清单显示 `state`。
- 中间版本:仍走 `checked` 分支(`rules/check` + `checkFlag`)。
- v2.2.x:仍自动回退旧门面接口。
- 版本探测只增加一次只读 `GET /rules/backups`;旧面板返回 404 时不会误判。
