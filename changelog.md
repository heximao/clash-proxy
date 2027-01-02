# 更新记录

## 2027-01-02 漏网之鱼归类：01-01 日志 0 条补录（候选全部已覆盖 / 广告类不落盘，自动化轮）

- 数据来源：`log/clashx-meta-log/2027-01-01_10-30-47`（`clashx.log` / `clashx_core_01_10-30-59.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，4 文件；`cp -R` 自 `~/.config/clash.meta/logs` 只读复制，未 mv/rm 源目录；源目录 01-01 前缀仅此一个文件夹，cp 前 `log/clashx-meta-log/` 为空、无同名目标无套娃；今日 2027-01-02 文件夹未处理）。同步准备：本轮开头 `git fetch` 无新提交，双向 `0  0`，工作区仅 `config.yaml` 未跟踪；skip-list 无 `manual` 项，`issues-domain.md` 0 项，三处一致。
- 提取量：候选 8 个（`match Match` 2 / `oc-cn-domain` 6），合计 231 次命中（mm 5 / oc 226）；主域归并 7 个；公网裸 IP 1（`1.1.1.1` ×1，`match Match`，无进程）；skip-list 命中 0（本轮裁决后复跑为 1，见下）；`manual` 命中 0；伪域名 0、探针 0、私有 IP 0。类别结构：微信系 `oc-cn-domain` 6 域占 226 次，`match Match` 仅 2 个主机（`hb-stockanalysis.ascendeum.com` ×4、`go.cfapi.ccwu.cc` ×1）。
- `check_coverage` 判定（7 主域 + 1 裸 IP）：covered 6 / uncovered 2（brand-anchor 1 条）。7 个实际主机复跑得 covered 3 / uncovered 1 → 本轮**真缺口 0 个**，无新增规则。
- 补录明细：无（0 条规则，0 文件）。7 个主域逐一落点如下，均无需补录。
- 未收录及原因：`ccwu.cc`（BRAND-ANCHOR 唯一锚点 `go.cfapi.ccwu.cc` @ proxy.yaml:129）——**判据 8 精确主机 ≠ 主域**：唯一命中子域 `go.cfapi.ccwu.cc` ×1 已由该 `DOMAIN-SUFFIX` 精确规则覆盖（实际主机复跑 COVERED），主域不扩，维持 2026-11-12 / 12-27 / 12-28 历轮裁决，避免冗余宽覆盖；`ascendeum.com`（`hb-stockanalysis.ascendeum.com` ×4，`match Match`，无进程字段）——RDAP 查证 GoDaddy.com, LLC 注册 + AWS Route53 NS，首页 title「Ascendeum - Ad Tech Strategy Consulting」、desc「Plan, shape, and manage the mechanics of your digital advertising infrastructure」，DoH CNAME → `stockanalysis-66v.pages.dev`（Cloudflare Pages），`hb-` 前缀 + stockanalysis 页面为 header bidding 投放页，判为**广告/追踪类**，按 AGENTS.md「广告/追踪类整批不落盘」纪律只记录不判断（不落 yaml、不进 issues-domain.md），已追加 skip-list `skip`（2027-01-02 轮新裁决）。
- 整批跳过（covered 5 主域 + 1 裸 IP，共 227 次命中）：微信系 5 域——`qlogo.cn`（`wx.qlogo.cn` ×158，`WeChat` ×151 / `WeChatAppEx Helper` ×7，见 wechat.yaml:10）、`qpic.cn`（`mmecoa.qpic.cn` ×34 + `mmbiz.qpic.cn` ×25（`WeChatAppEx Helper` ×13 / `WeChat` ×11 / `firefox` ×1）= 59，见 wechat.yaml:11）、`weixin.com`（`shortcloud.weixin.com` ×4，见 wechat.yaml:4）、`weixinbridge.com`（`cube.weixinbridge.com` ×4，见 wechat.yaml:12）、`servicewechat.com`（主域 ×1，见 wechat.yaml:6）；裸 IP `1.1.1.1` ×1（见 proxy.yaml:171 `IP-CIDR,1.1.1.1/32,no-resolve`）。均 `oc-cn-domain` 命中、规则集先于本地 yaml 匹配属预期，不逐个处理。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` 新增 0、`skip` 新增 1（`ascendeum.com`）；AGENTS.md「已裁决结论」清单与新 `skip` 项的同步按受保护文件纪律延后至交互式会话第 0 节对齐检查）。
- 自检结果：本轮无 yaml 编辑，仍执行 `find_duplicates.py`（扫描 20 文件）：文件内重复 0；跨文件重复 1 条 `DOMAIN-SUFFIX,ibkr.com.cn`（`direct.yaml` + `ibkr.yaml`）——**非本轮引入**，系 2026-12-03 `.cn` 域名并入 `direct.yaml` 的迁移遗留基线（12-09 起连续记录，留交互式会话定案），`DUPLICATES.md` / `duplicates.json` 内容未变故未入库；`check_coverage` 复跑确认 7 个实际主机 covered 3 / uncovered 1（唯一 uncovered 为广告类 `hb-stockanalysis.ascendeum.com`，已裁决不落盘）；skip-list 追加后重跑提取脚本，候选降为 7、`# skipped` 段正确收录 `ascendeum.com`。
- Git：main 提交（`changelog.md` + `.agents/skills/fill-domains-from-log/scripts/extract-match-domains/skip-list.txt` + `.agents/memory/2027-01-02.md`）→ push → 校验 `0  0`（commit hash 回填顺延下轮）。

## 2027-01-01 漏网之鱼归类：12-31 日志 1 条网易易盾域补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-12-31_12-31-55`（`clashx.log` / `clashx_core_31_12-32-08.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，4 文件；`cp -R` 自 `~/.config/clash.meta/logs` 只读复制，未 mv/rm 源目录；源目录 12-31 前缀仅此一个文件夹，cp 前 `log/clashx-meta-log/` 为空、无同名目标无套娃；`diff -rq` 确认副本与源完全一致；今日 2027-01-01 文件夹未处理）。同步准备：`git fetch` 发现 bot 提交 `6d0de32..f721204`（reject.yaml 自动合并 +306 行），`git pull --rebase` 快进后双向 `0  0`，工作区仅 `config.yaml` 未跟踪；skip-list 无 `manual` 项，`issues-domain.md` 0 项，三处一致。
- 提取量：候选 10 个（`match Match` 0 / `oc-cn-domain` 10），合计 131 次命中；主域归并 8 个；公网裸 IP 0；skip-list 命中 0；`manual` 命中 0；伪域名 0、探针 0、私有 IP 0。本轮无 `match Match` 类别，全部为微信系 / 网易系 `oc-cn-domain` 命中。
- `check_coverage` 判定（8 主域）：covered 7 / uncovered 1（`163.com`，附 4 条 BRAND-ANCHOR 均系同主域子域）。
- 补录明细（1 条规则，1 文件）：
  - **`direct.yaml`（+1，payload 637 → 638）**：既有组「网易门户 / CDN（2026-10-21 漏网之鱼补录）」追加 `DOMAIN-SUFFIX,dun.163.com`——`c.dun.163.com` ×2（`firefox`，`oc-cn-domain`）。依据：**判据 8**（既有 `DOMAIN,www.163.com` @ :938 / `DOMAIN-SUFFIX,api.iplay.163.com` @ :914 / `DOMAIN-SUFFIX,house.163.com` @ :943 精确规则均不覆盖 `c.dun.163.com`）+ **同组同族先例**（12-08 已按易盾域在该组收 `126.net`，注释明确「cstaticdun.126.net 为网易易盾验证码静态资源」；本轮 `c.dun.163.com` 为网易易盾验证码接口，同属 Yidun 服务）。按本组既有「精确子域、不铺厂商主域」约定只收 `dun.163.com` 子域，不加 `DOMAIN-SUFFIX,163.com`（与 `tencent.com` 同理，避免宽主域与其它文件子域分组语义冲突）。
- 未收录及原因：无（除 covered 外无剩余候选，无无主端点、无广告追踪类）。
- 整批跳过（covered 7 主域，共 129 次命中）：微信系 6 域——`qlogo.cn`（`wx.qlogo.cn` ×95，`WeChat` ×91 / `WeChatAppEx Helper` ×4，见 wechat.yaml:10）、`qpic.cn`（`mmbiz.qpic.cn` ×18 + `mmecoa.qpic.cn` ×4 + `wework.qpic.cn` ×1 = 23，见 wechat.yaml:11）、`weixin.com`（`shortcloud.weixin.com` ×4，见 wechat.yaml:4）、`wechat.com`（`mmhead.c2c.wechat.com` ×2，见 wechat.yaml:5）、`servicewechat.com`（`res.servicewechat.com` ×1，见 wechat.yaml:6）、`weixinbridge.com`（`cube.weixinbridge.com` ×1，见 wechat.yaml:12）；网易系 1 域——`126.net`（`cstaticdun.126.net` ×3，见 direct.yaml:947，12-08 已按易盾域收录）。均为 `oc-cn-domain` 命中、规则集先于本地 yaml 匹配属预期，不逐个处理。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` / `skip` 新增均 0，本轮无新裁决项，AGENTS.md 清单无需同步）。
- 自检结果：`find_duplicates.py` 扫描 20 文件，文件内重复 0；跨文件重复 1 条 `DOMAIN-SUFFIX,ibkr.com.cn`（`direct.yaml` + `ibkr.yaml`）——**非本轮引入**，系 2026-12-03 `.cn` 域名并入 `direct.yaml` 的迁移遗留基线（12-09 起连续记录，本轮未动：两文件路由分组归属未实证，擅自删行可能改变实际策略，留交互式会话定案）；`yaml.safe_load` 校验 `direct.yaml`（payload 638）通过；`check_coverage` 复跑确认 `dun.163.com` / `c.dun.163.com` 均 COVERED（covered 2 / uncovered 0）。
- Git：main 提交（`direct.yaml` + `scripts/find-duplicates/duplicates.json` + `changelog.md` + `.agents/memory/2026-12-31.md`（上轮空轮遗留未跟踪）+ `.agents/memory/2027-01-01.md`；`DUPLICATES.md` 内容未变故未入库）→ push → 校验 `0  0`。

## 2026-12-30 漏网之鱼归类：12-29 日志 2 条 RDAP / 查询端点补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-12-29_08-44-28`（`clashx.log` / `clashx_core_29_08-44-40.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，4 文件；`cp -R` 自 `~/.config/clash.meta/logs` 只读复制，未 mv/rm 源目录；源目录 12-29 前缀仅此一个文件夹，cp 前 `log/clashx-meta-log/` 为空、无同名目标无套娃；今日 12-30 文件夹未处理）。同步准备：`git fetch` 发现 bot 提交 `f8e9ad5..e297aed`（reject.yaml 自动合并 +3777 行），`git pull --rebase` 快进后双向 `0  0`，工作区仅 `config.yaml` 未跟踪；skip-list 无 `manual` 项，`issues-domain.md` 0 项，三处一致。
- 提取量：候选 26 个（`match Match` 11 / `oc-cn-domain` 15），合计 163 次命中（mm 17 / oc 146）；主域归并 20 个；公网裸 IP 0；skip-list 命中 1（`flffetre.net` ×5）；`manual` 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定（20 主域）：covered 14 / uncovered 6（brand-anchor 30 条）；26 个实际主机复跑得 covered 24 / uncovered 2 → 本轮真缺口仅 2 个主机。
- 补录明细（2 条规则，1 文件）：
  - **`direct.yaml`（+2，payload 635 → 637）**：既有组「域名查询 / RDAP（2026-11-28 漏网之鱼补录）」追加：
    - `DOMAIN,rdap.nic.us`——`rdap.nic.us` ×2（`curl`，`match Match`）。依据：**判据 1 同标签 TLD 变体**（同族 `rdap.nic.download` / `.me` / `.co` / `.tech` / `.tv` / `.fit` / `.ms` 与 `whois.nic.us` 均已落库），.us 注册局 RDAP 端点（NeuStar 运营）；AGENTS.md「agent 自用查询端点 → direct.yaml 域名查询/RDAP 组」已裁决。按同组既有做法用精确 `DOMAIN` 主机收录，不扩 `nic.us` 主域（判据 8，避免误覆盖他人 `*.nic.us` 子域）。
    - `DOMAIN-SUFFIX,urlscan.io`——`urlscan.io` ×2（`curl`，`match Match`）。依据：AGENTS.md 已裁决 agent 自用查询端点归本组（同组先例 `rdap.org` @ :247、`verisign.com` @ :253、`crt.sh` @ :254）；历轮归属判定多次以 urlscan 抓取结果为实证来源，可直连。
- 未收录及原因（判据 8 精确主机已覆盖，主域不扩）：`ss2.us`（唯一命中 `x.ss2.us` ×2，`curl`，已由 direct.yaml:232 `DOMAIN-SUFFIX,x.ss2.us` 覆盖，12-28 轮补录）；`ccwu.cc`（唯一命中 `go.cfapi.ccwu.cc` ×1，已由 proxy.yaml:129 覆盖，12-27 轮已裁定不扩）；`tencent.com.cn`（唯一命中 `cloud.tencent.com.cn` ×1，已由 direct.yaml:972 覆盖）；`workers.dev`（PSL 公共后缀，唯一命中 `rapid-disk-29c72222.he-ximao.workers.dev` ×1，已由 proxy.yaml:328 `DOMAIN-SUFFIX,he-ximao.workers.dev` 覆盖）。
- 整批跳过：covered 14 主域——微信系 6 域 `qlogo.cn`（`wx.qlogo.cn` ×91，`WeChat` ×86 / `WeChatAppEx Helper` ×5，见 wechat.yaml:10）、`qpic.cn`（`mmbiz.qpic.cn` ×22 + `mmecoa.qpic.cn` ×5 + `wxpay.qpic.cn` ×1 = 28，见 wechat.yaml:11）、`weixin.com`（`shortcloud.weixin.com` ×6，见 wechat.yaml:4）、`weixinbridge.com`（`cube.weixinbridge.com` ×3，见 wechat.yaml:12）、`wechat.com`（`mmhead.c2c.wechat.com` ×2，见 wechat.yaml:5）、`servicewechat.com`（主域 ×1 + `res.servicewechat.com` ×1，见 wechat.yaml:6）——均 `oc-cn-domain` 命中，规则集先于本地 yaml 匹配属预期；`websaas.cn`（`www.` ×7 + `custompages.` ×1 + `error.` ×1 = 9，见 direct.yaml:1060）与 `dbappsecurity.com.cn`（`www.` ×1，见 direct.yaml:1059）——12-28 轮安恒信息组补录已到位；`deli-tools.com`（`www.deli-tools.com` ×3，见 direct.yaml:121）、`kernel.org`（`cdn.kernel.org` ×2，见 direct.yaml:547）、`macvendors.com`（`api.macvendors.com` ×3 + 主域 ×1，见 proxy.yaml:1642）——三者 12-28 轮补录；`smjcdh.top`（`sub-1.` ×2，见 proxy.yaml:61）、`githubusercontent.com`（`gist.` ×1，见 github.yaml:4）、`smallstrawberry.com`（`sub1.` ×1，见 direct.yaml:8）——三者 12-27 轮已跳过；skip-list 命中 `flffetre.net` ×5（`curl`，无主端点，12-29 轮定案 `skip`）。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` / `skip` 新增均 0，本轮无新裁决项，AGENTS.md 清单无需同步）。
- 自检结果：`find_duplicates.py` 扫描 20 文件，文件内重复 0；跨文件重复 1 条 `DOMAIN-SUFFIX,ibkr.com.cn`（`direct.yaml` + `ibkr.yaml`）——**非本轮引入**，系 2026-12-03 `.cn` 域名并入 `direct.yaml` 的迁移遗留基线（12-09 起连续记录），按 skill 第 9 节保留待交互式会话定案；`yaml.safe_load` 校验 `direct.yaml`（payload 637）通过；`check_coverage` 复跑确认 `rdap.nic.us` / `urlscan.io` 均 COVERED（covered 2 / uncovered 0）。
- Git：main 提交（`direct.yaml` + `scripts/find-duplicates/duplicates.json` + `changelog.md` + `.agents/memory/2026-12-30.md`；`DUPLICATES.md` 内容未变故未入库）→ push → 校验 `0  0`。

## 2026-12-29 漏网之鱼归类：12-28 日志 9 条规则补录 + 1 无主端点裁决（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-12-28_08-33-56`（`clashx.log` / `clashx_core_28_08-34-06.log` / `clashx_core_28_18-02-27.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，5 文件；`cp -R` 自 `~/.config/clash.meta/logs` 只读复制，未 mv/rm 源目录；源目录 12-28 前缀仅此一个文件夹，cp 前 `log/clashx-meta-log/` 为空、无同名目标无套娃；`diff -rq` 确认副本与源完全一致；今日 12-29 文件夹未处理）。同步准备：`git fetch` 发现 bot 提交 `8705978..8bd2c16`（reject.yaml 自动合并 +412 行），`git pull --rebase` 快进后双向 `0  0`，工作区仅 `config.yaml` 未跟踪；skip-list 无 `manual` 项，`issues-domain.md` 0 项，三处一致。
- 提取量：候选 19 个（`match Match` 9 / `oc-cn-domain` 10），合计 91 次命中；主域归并 15 个；公网裸 IP 0；skip-list 命中 0；`manual` 命中 0；伪域名 124（均为 `adb-31fd171d-vbezpc` 无 TLD 主机名）、探针 0、私有 IP 0。
- `check_coverage` 判定（15 主域）：covered 5 / uncovered 10（brand-anchor 12 条，均系同厂商既有精确主机，按判据 8 只补实际命中主机）。
- 补录明细（9 条规则，2 文件）：
  - **`direct.yaml`（+8，payload 627 → 635）**：
    - 既有组「证书验证（2026-06-25 补录）」追加 3 条精确证书端点：`DOMAIN-SUFFIX,crt.r2m04.amazontrust.com`（`crt.r2m04.amazontrust.com` ×1，`trustd`，12:34:12，`match Match`）、`DOMAIN-SUFFIX,crt.rootca1.amazontrust.com`（`crt.rootca1.amazontrust.com` ×1，`trustd`，12:34:11，`match Match`）、`DOMAIN-SUFFIX,x.ss2.us`（×1，`trustd`，12:34:10，`match Match`）。依据：**判据 8 精确证书端点 + 同组既有先例**（`crt.r2m02` / `crt.rootg2` / `cacerts.geotrust.com`）——Amazon Trust Services 的 CRL 端点；`x.ss2.us` DoH CNAME → `sfcrl.godaddy.com.akadns.net`，RDAP `rdap.nic.us` 注册商 GoDaddy.com, LLC（注册 2015-04-16），系 GoDaddy/Starfield CA 的 CRL 分发主机。三个主域（`amazontrust.com` / `ss2.us`）均不扩，只收实际命中的精确主机。
    - 既有组「国内站点 / 社区」追加 `DOMAIN-SUFFIX,deli-tools.com`——`www.deli-tools.com` ×2（`Google Chrome for Testing Helper (Aperitif)`，14:15，`oc-cn-domain` 走 DIRECT）。依据：首页 200 title「得力工具官网」，DoH NS `dns19/dns20.hichina.com`（阿里云国内解析）+ CNAME 经 `saaswaf.com` → `dbappwaf.cn`（国内 WAF），国内厂商站点归 `direct.yaml`。
    - 既有组「腾讯云（2026-10-02 漏网之鱼补录）」追加 `DOMAIN-SUFFIX,cloud.tencent.com.cn`——×1（`curl`，18:26，`oc-cn-domain`）。依据：**判据 1 同标签 `.cn` 变体**（库内 `cloud.tencent.com` @ direct.yaml:940）+ **判据 6 精确子域不扩 `tencent.com.cn` 主域**；DoH CNAME `cloud.tencentcs.cn` → `eo.dnse5.com`（腾讯云 EdgeOne），首页 200 title「腾讯云 产业智变·云启未来 - 腾讯」。
    - 既有组「开源项目 / 开发者资源」追加 `DOMAIN-SUFFIX,kernel.org`——`cdn.kernel.org` ×2（`curl`，19:22，`match Match`）。依据：首页 200 title「The Linux Kernel Archives」，与同组 ffmpeg / videolan / postgresql / f-droid 同类开源资源站。
  - **`direct.yaml` 新组「安恒信息 / DBAPPSecurity（2026-12-28 漏网之鱼补录）」（+2）**：`DOMAIN-SUFFIX,dbappsecurity.com.cn`——`tapi.dbappsecurity.com.cn` ×1（`oc-cn-domain`，14:15）；DoH NS `ns3/ns4.dnsv4.com`（DNSPod 企业版），首页 200 title「安恒信息-数字安全和数据要素领军企业」，`.cn` 按用户 2026-10-22 裁定归 `direct.yaml`。`DOMAIN-SUFFIX,websaas.cn`——`custompages.websaas.cn` ×3 + `error.websaas.cn` ×1（`oc-cn-domain`，14:15，与 `tapi.dbappsecurity.com.cn` 同秒同批）；TLS 证书 `O=杭州安恒信息技术股份有限公司; CN=*.websaas.cn`、`error.` 响应头 `server: DbAppWAF-Cache`、CNAME 经华为云 CDN（`cdnhwc1.com`）——**判据 2 同厂商兄弟域**（同属安恒信息），与 `dbappsecurity.com.cn` 同组。
  - **`proxy.yaml`（+1，payload 1213 → 1214）**：新组「海外站点 / 服务（2026-12-28 漏网之鱼补录）」追加 `DOMAIN-SUFFIX,macvendors.com`——`api.macvendors.com` ×2（`curl`，16:14 / 16:16，`match Match`）。依据：首页 200 title「MAC Address Lookup Tool & Vendor Finder | MACVendors.com」（MAC 地址厂商查询 API），DoH NS `ian/kiki.ns.cloudflare.com`、RDAP 空响应，无国内实证 → 按 2026-10-28 裁定海外杂项归 `proxy.yaml`。
- 未收录及原因：`geotrust.com` 主域不扩——唯一命中即 `cacerts.geotrust.com` ×1（`trustd`），已由 direct.yaml:220 精确规则覆盖（判据 8，精确主机 ≠ 主域覆盖）。`flffetre.net`（×3，`firefox`，13:26，`match Match`）——**无主端点，不归类**：RDAP Squarespace Domains II LLC 注册 2026-08-20 + Google Cloud DNS（`ns-cloud-b1~b4.googledomains.com`）+ 首页 HTTP/HTTPS 均 404 `openresty`（150 字节）无内容 + wayback 无快照 + urlscan 2026-12-10 抓取仅 2 请求 750 字节、apexDomainAgeDays 0 + 仅浏览器进程无产品指向，同 proigor / veritaresources 特征，已同步追加 skip-list（`skip` 模式），不进 `issues-domain.md`。
- 整批跳过：covered 5 主域——`qlogo.cn`（`wx.qlogo.cn` ×48，`WeChat` ×45 / `WeChatAppEx Helper` ×3，见 `wechat.yaml:10`）、`qpic.cn`（`mmbiz.qpic.cn` ×10 + `wework.qpic.cn` ×2，见 `wechat.yaml:11`）、`weixin.com`（`shortcloud.weixin.com` ×7，见 `wechat.yaml:4`）、`servicewechat.com`（主域 ×1，见 `wechat.yaml:6`）——四者均微信系 `oc-cn-domain` 命中，规则集先于本地 yaml 匹配属预期；`openh264.org`（`ciscobinary.openh264.org` ×3 + 主域 ×1，`curl`，见 `proxy.yaml:1636`，12-27 轮已补录）。
- 待人工确认：无新增 `manual` 项（`issues-domain.md` 维持 0 项）；skip-list 新增 `skip` 1 项 `flffetre.net`（AGENTS.md 已裁决清单同步延后至交互式会话）。
- 自检结果：`find_duplicates.py` 扫描 20 文件，文件内重复 0；跨文件重复 1 条 `DOMAIN-SUFFIX,ibkr.com.cn`（`direct.yaml` + `ibkr.yaml`）——**非本轮引入**，系 2026-12-03 `.cn` 域名并入 `direct.yaml` 的迁移遗留基线（12-09 起连续记录），按 skill 第 9 节保留待交互式会话定案；`yaml.safe_load` 校验 `direct.yaml`（payload 635）、`proxy.yaml`（payload 1214）均通过；`check_coverage` 复跑确认本轮 9 个新域全部 COVERED（covered 9 / uncovered 0）。
- Git：main 提交（`direct.yaml` + `proxy.yaml` + skip-list.txt + `scripts/find-duplicates/duplicates.json` + `changelog.md` + `.agents/memory/2026-12-29.md`；`DUPLICATES.md` 内容未变故未入库）→ push → 校验 `0  0`。

## 2026-12-28 漏网之鱼归类：12-27 日志 1 条规则补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-12-27_09-32-40`（`clashx.log` / `clashx_core_27_09-32-55.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，4 文件；`cp -R` 自 `~/.config/clash.meta/logs` 只读复制，未 mv/rm 源目录；源目录 12-27 前缀仅此一个文件夹，cp 前 `log/clashx-meta-log/` 为空、无同名目标无套娃；`diff -rq` 确认副本与源完全一致；今日 12-28 文件夹未处理）。同步准备：`git fetch` 发现 bot 提交 `7f4abc1..fe35a88`（reject.yaml 自动合并 +395 行），`git pull --rebase` 快进后双向 `0  0`，工作区仅 `config.yaml` 未跟踪；skip-list 无 `manual` 项，`issues-domain.md` 0 项，三处一致。
- 提取量：候选 9 个（`match Match` 1 / `oc-cn-domain` 8），合计 141 次命中；主域归并 8 个；公网裸 IP 0；skip-list 命中 0；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定（8 主域）：covered 7 / uncovered 1（brand-anchor 0）。
- 补录明细（1 条规则，1 文件）：
  - **`proxy.yaml`（+1，payload 1212 → 1213）**：新组「海外站点 / 服务（2026-12-27 漏网之鱼补录）」追加 `DOMAIN-SUFFIX,openh264.org`——`ciscobinary.openh264.org` ×1（`firefox`，09:38:39，`match Match`，与 mozilla.org 更新请求同批，系 Firefox 下载 OpenH264 插件）。依据：Cisco OpenH264 开源 H.264 编解码器项目官方域；RDAP `rdap.publicinterestregistry.org` 注册商 Amazon Registrar, Inc.（handle 468）、注册 2013-10-19 + NS 四段 awsdns；DoH `ciscobinary` 子域 CNAME → `d156sk07toobyl.cloudfront.net`（AWS CloudFront），根路径 S3 AccessDenied、二进制路径 `/openh264-2.6.0-win64.dll.bz2` 返回 200；无国内实证 → 按 2026-10-28 裁定海外杂项归 `proxy.yaml`（同类先例 `avacdn.net` AWS S3/CloudFront 静态 CDN）。
- 未收录及原因：无。无主端点 0、广告/追踪 0、伪域名/探针 0、公网裸 IP 0。
- 整批跳过：covered 7 主域——微信系 6 域 `qlogo.cn`（`wx.qlogo.cn` ×100 + `thirdwx.qlogo.cn` ×1 = 101，`WeChat` ×91 / `WeChatAppEx Helper` ×9 / `firefox` ×1，见 `wechat.yaml:10`）、`qpic.cn`（`mmbiz.qpic.cn` ×21，`WeChatAppEx Helper` ×11 / `WeChat` ×10，见 `wechat.yaml:11`）、`weixin.com`（`shortcloud.weixin.com` ×11，见 `wechat.yaml:4`）、`weixinbridge.com`（`cube.weixinbridge.com` ×4，见 `wechat.yaml:12`）、`wechatpay.cn`（`short.snspay.wechatpay.cn` ×2，见 `wechat.yaml:15`）、`servicewechat.com`（主域 ×1，见 `wechat.yaml:6`）——均 `oc-cn-domain` 命中，规则集先于本地 yaml 匹配属预期；`3.cn`（`3.cn` ×1，`curl`，见 `direct.yaml:377`，12-27 轮京东组已补录）。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` / `skip` 新增均 0，本轮无新裁决项，AGENTS.md 清单无需同步）。
- 自检结果：`find_duplicates.py` 扫描 20 文件，文件内重复 0；跨文件重复 1 条 `DOMAIN-SUFFIX,ibkr.com.cn`（`direct.yaml` + `ibkr.yaml`）——**非本轮引入**，系 2026-12-03 `.cn` 域名并入 `direct.yaml` 的迁移遗留基线（12-09 起连续记录），按 skill 第 9 节保留待交互式会话定案；`yaml.safe_load` 校验 `proxy.yaml`（payload 1213）通过；`check_coverage` 复跑确认 `openh264.org` 已 COVERED（covered 1 / uncovered 0）。
- Git：main 提交（`proxy.yaml` + `scripts/find-duplicates/duplicates.json` + `changelog.md` + `.agents/memory/2026-12-28.md`；`DUPLICATES.md` 内容未变故未入库）→ push → 校验 `0  0`。

## 2026-12-27 漏网之鱼归类：12-26 日志 16 条规则补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-12-26_09-25-07`（`clashx.log` / `clashx_core_26_09-25-22.log` / `clashx_core_26_18-39-26.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，5 文件；`cp -R` 自 `~/.config/clash.meta/logs` 只读复制，未 mv/rm 源目录；源目录 12-26 前缀仅此一个文件夹，cp 前 `log/clashx-meta-log/` 为空、无同名目标无套娃；`diff -rq` 确认副本与源完全一致；今日 12-27 文件夹未处理）。同步准备：`git fetch` 发现 bot 提交 `514924f..c328a46`（两条 reject.yaml 自动合并提交，合计 +769 行），`git pull --rebase` 快进后双向 `0  0`，工作区仅 `config.yaml` 未跟踪；skip-list 无 `manual` 项，`issues-domain.md` 0 项，三处一致。
- 提取量：候选 50 个（`match Match` 5 / `oc-cn-domain` 45），合计 350 次命中；主域归并 30 个；公网裸 IP 0；skip-list 命中 0；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定（30 主域）：covered 12 / uncovered 18（brand-anchor 5 条：`jd.hk` ← `jd.com`、`ccwu.cc` ← `go.cfapi.ccwu.cc`、`workers.dev` ← `developers/he-ximao/universal-nav-registry-production.cfapi.workers.dev` 为 PSL 公共后缀子域锚点，按具体主机判）。
- 补录明细（16 条规则，1 文件）：
  - **`direct.yaml`（+16，payload 611 → 627）**：既有组「京东（2026-12-09 漏网之鱼补录）」追加 `3.cn`、`7fresh.com`、`healthjd.com`、`jd.hk`、`jdcloud.com`、`jdcloud-oss.com`、`jddj.com`、`jdh.com`、`jdl.com`、`jhscm.com`、`jingdong.com`、`jingdonghealth.cn`、`jingxi.com`、`jkcsjd.com`、`vipmro.com`、`yiyaojd.com`——全部 `oc-cn-domain` 命中、`firefox` 12:11:35 同秒批量 `sso.*` 探测（每域 3 次，`jdcloud-oss.com` 为 `s3.cn-north-1.jdcloud-oss.com` ×2；`3.cn` 为 `dc.3.cn` ×5 + `jstatic.3.cn` ×3 + `cds.3.cn` ×1 共 9 次）。依据：DoH NS 全部实证京东自有 DNS——`ns1-5.jd.com`（`healthjd.com` / `jd.hk` / `jdl.com` / `jingxi.com` / `jkcsjd.com`）、`ns1-5.jdcache.com`（`7fresh.com` / `jddj.com` / `jdh.com` / `jingdong.com` / `jingdonghealth.cn` / `yiyaojd.com`，`jhscm.com` 为 `ns1-4.jhscm.com` + `ns5.jdcache.com`）、`ns5-6.jdgslb.com`（`jdcloud.com` / `jdcloud-oss.com` / `vipmro.com`）；`https://3.cn/` 302 → `https://www.jd.com/` 首页 title「京东(JD.COM)-正品低价、品质保障…」实证京东短域名；`7fresh.com` Verisign RDAP 注册商 Xin Net；**判据 5 品牌/厂商已落盘**（同文件既有京东组）+ 判据 2 同厂商兄弟域；2026-10-28 裁定国内厂商杂项归 `direct.yaml`。
- 未收录及原因：`ccwu.cc` 主域不扩（唯一命中 `go.cfapi.ccwu.cc` ×1，`match Match`，已由 `proxy.yaml:129` `DOMAIN-SUFFIX,go.cfapi.ccwu.cc` 覆盖，实际主机复跑 COVERED，判据 8）；`workers.dev` 主域不扩（PSL 公共后缀，唯一命中 `rapid-disk-29c72222.he-ximao.workers.dev` ×1，`match Match`，已由 `proxy.yaml:328` `DOMAIN-SUFFIX,he-ximao.workers.dev` 覆盖，实际主机复跑 COVERED）。
- 整批跳过：covered 12 主域——微信系 6 域 `qlogo.cn`（`wx.qlogo.cn` ×97 + `mmbiz.qlogo.cn` ×5 = 102，`WeChat` ×84 / `WeChatAppEx Helper` ×18，见 `wechat.yaml:10`）、`qpic.cn`（`mmbiz.qpic.cn` ×23 + `mmecoa.qpic.cn` ×3 = 26，见 `wechat.yaml:11`）、`weixin.com`（`shortcloud.weixin.com` ×4，见 `wechat.yaml:4`）、`weixinbridge.com`（`cube.weixinbridge.com` ×4，见 `wechat.yaml:12`）、`wechat.com`（`mmhead.c2c.wechat.com` ×2，见 `wechat.yaml:5`）、`servicewechat.com`（主域 ×1，见 `wechat.yaml:6`）——均 `oc-cn-domain` 命中，规则集先于本地 yaml 匹配属预期；`360buyimg.com`（16 子域共 137 次，`firefox`，见 `direct.yaml:367`，12-09 轮补录）、`300hu.com`（`jvod.` ×11 + `vod.` ×1 = 12，见 `direct.yaml:369`）、`jdpay.com`（`sso.jdpay.com` ×3，见 `direct.yaml:368`）——京东组既有规则；`smjcdh.top`（`sub-1.smjcdh.top` ×2，`match Match`，见 `proxy.yaml:61`）、`githubusercontent.com`（`gist.githubusercontent.com` ×1，`match Match`，见 `github.yaml:4`）、`smallstrawberry.com`（`sub1.smallstrawberry.com` ×1，`match Match`，见 `direct.yaml:8`）。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` / `skip` 新增均 0，本轮无新裁决项，AGENTS.md 清单无需同步）。
- 自检结果：`find_duplicates.py` 扫描 20 文件，文件内重复 0；跨文件重复 1 条 `DOMAIN-SUFFIX,ibkr.com.cn`（`direct.yaml` + `ibkr.yaml`）——**非本轮引入**，系 2026-12-03 `.cn` 域名并入 `direct.yaml` 的迁移遗留基线（12-09 起连续记录），按 skill 第 9 节保留待交互式会话定案；`yaml.safe_load` 校验 `direct.yaml`（payload 627）通过；`check_coverage` 复跑确认 16 新域全部 COVERED（covered 16 / uncovered 0）。
- Git：main 提交（`direct.yaml` + `scripts/find-duplicates/duplicates.json` + `changelog.md` + `.agents/memory/2026-12-27.md`；`DUPLICATES.md` 内容未变故未入库）→ push → 校验 `0  0`。

## 2026-12-25 漏网之鱼归类：12-24 日志 2 条规则补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-12-24_09-15-38`（`clashx.log` / `clashx_core_24_09-15-57.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，4 文件；`cp -R` 自 `~/.config/clash.meta/logs` 只读复制，未 mv/rm 源目录；源目录 12-24 前缀仅此一个文件夹，cp 前 `log/clashx-meta-log/` 为空、无同名目标无套娃；`diff -rq` 确认副本与源完全一致；今日 12-25 文件夹未处理）。同步准备：`git fetch` 发现 bot 提交 `63c0fda..e18a87e`（reject.yaml 自动合并 +373 行），`git pull --rebase` 快进后双向 `0  0`，工作区仅 `config.yaml` 未跟踪；skip-list 无 `manual` 项，`issues-domain.md` 0 项，三处一致。
- 提取量：候选 20 个（`match Match` 7 / `oc-cn-domain` 13）；主域归并 16 个；公网裸 IP 0；skip-list 命中 1（`example.com`）；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定（16 主域）：covered 14 / uncovered 2（brand-anchor 14 条均 `nic.tv` 系既有精确主机 `whois.nic.*` / `rdap.nic.*` @ direct.yaml）。
- 补录明细（2 条规则，1 文件）：
  - **`direct.yaml`（+2，payload 609 → 611）**：
    - 「国内 CDN / 图片」组追加 `DOMAIN-SUFFIX,jinyingimage.com`——`image.jinyingimage.com` ×1（`curl`，`oc-cn-domain`）。依据：DoH NS `vip7/vip8.alidns.com`（与 12-23 轮补录的 `hhmage.com` / `jisuimage.com` 同一 NS 族），且 12-23 轮实证 `hhmage.com` 根路径 TLS 证书 CN=`image.jinyingimage.com`（同文件同组先例，判据 2 兄弟域 + 同文件成组约定）；主域 DoH CNAME → `image.jinyingimage.com`；Verisign RDAP 注册商 GoDaddy.com, LLC、注册 2023-09-20、到期 2027-09-20 + 中文拼音图床名 → 国内图片资源域。
    - 「域名查询 / RDAP（2026-11-28 漏网之鱼补录）」组追加 `DOMAIN,rdap.nic.tv`——`rdap.nic.tv` ×1（`curl`，`match Match`）。依据：`.tv` 注册局 RDAP 端点（Verisign 运营），**判据 1 同标签 TLD 变体**（库内已有 `rdap.nic.download` / `.me` / `.co` / `.tech` / `.fit` / `.ms` 与 `whois.nic.io` 等整族）；按同组既有做法用精确 `DOMAIN` 主机收录，不扩 `nic.tv` 主域后缀（避免误覆盖他人子域，判据 8）。
- 未收录及原因：`nic.tv` 主域未扩——唯一命中即 `rdap.nic.tv`，已按精确 `DOMAIN` 主机收录（同组 `whois.nic.*` / `rdap.nic.*` 一律精确主机策略，判据 8）。
- 整批跳过：covered 14 主域——微信系 6 域 `qlogo.cn`（`wx.qlogo.cn` ×85，`WeChat` ×82 + `WeChatAppEx Helper` ×3，见 `wechat.yaml:10`）、`qpic.cn`（`mmbiz.qpic.cn` ×19，见 `wechat.yaml:11`）、`weixinbridge.com`（`cube.weixinbridge.com` ×3，见 `wechat.yaml:12`）、`wechat.com`（`mmhead.c2c.wechat.com` ×2，见 `wechat.yaml:5`）、`weixin.com`（`shortcloud.weixin.com` ×2，见 `wechat.yaml:4`）、`servicewechat.com`（主域 ×1，见 `wechat.yaml:6`）——均为 `oc-cn-domain` 命中，规则集先于本地 yaml 匹配属预期；`moduzytupian.com`、`hhmage.com`、`jisuimage.com`、`usergrowth.com.cn`、`bdxiguastatic.com`、`huaban.com`（见 `direct.yaml:660/663/666/766/830/118`）——六者均系 12-23 轮补录规则已到位，本轮为同批日志回放；`iyf.tv`（见 `streaming.yaml:43`）、`meshplay.net`（见 `proxy.yaml:98`）——12-23 轮补录已到位；skip-list 命中 `example.com` ×1（`curl`，IANA 保留测试域名）。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` / `skip` 新增均 0，本轮无新裁决项，AGENTS.md 清单无需同步）。
- 自检结果：`find_duplicates.py` 扫描 20 文件，文件内重复 0；跨文件重复 1 条 `DOMAIN-SUFFIX,ibkr.com.cn`（`direct.yaml` + `ibkr.yaml`）——**非本轮引入**，系 2026-12-03 `.cn` 域名并入 `direct.yaml` 的迁移遗留基线（12-09 起连续记录），按 skill 第 9 节保留待交互式会话定案；`yaml.safe_load` 校验 `direct.yaml`（payload 611）通过；`check_coverage` 复跑确认 `jinyingimage.com` / `rdap.nic.tv` 均 COVERED（covered 2 / uncovered 0，`nic.tv` 主域按设计未扩）。
- Git：main 提交（`direct.yaml` + `scripts/find-duplicates/duplicates.json` + `changelog.md` + `.agents/memory/2026-12-25.md`；`DUPLICATES.md` 内容未变故未入库）→ push → 校验 `0  0`。

## 2026-12-24 漏网之鱼归类：12-23 日志 9 条规则补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-12-23_08-15-17`（`clashx.log` / `clashx_core_23_08-15-41.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，4 文件；`cp -R` 自 `~/.config/clash.meta/logs` 只读复制，未 mv/rm 源目录；源目录 12-23 前缀仅此一个文件夹，cp 前 `log/clashx-meta-log/` 为空、无同名目标无套娃；`diff -rq` 确认副本与源目录完全一致；今日 12-24 文件夹未处理）。同步准备：`git fetch` 发现 bot 提交 `f82eb2b..4bc03d5`（reject.yaml 自动合并 +386 行），`git pull --rebase` 快进后双向 `0  0`，工作区仅 `config.yaml` 未跟踪；skip-list 无 `manual` 项，`issues-domain.md` 0 项，三处一致。
- 提取量：候选 19 个（`match Match` 6 / `oc-cn-domain` 13）；主域归并 20 个；公网裸 IP 0；skip-list 命中 0；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定（20 主域）：covered 9 / uncovered 10（brand-anchor 4 条均 `onetrust.com` 系既有精确主机 `cdn-ukwest.onetrust.com` / `privacyportal-uk.onetrust.com` / `geolocation.onetrust.com` / `www.onetrust.com` @ proxy.yaml）。
- 补录明细（9 条规则，3 文件）：
  - **`direct.yaml`（+7，payload 602 → 609）**：
    - 「抖音 / 头条 CDN 与网页版」组追加 `DOMAIN-SUFFIX,ixigua.com` 与 `DOMAIN-SUFFIX,bdxiguastatic.com`——`www.ixigua.com` ×2、`lf3-cdn-tos.bdxiguastatic.com` ×12（均 `firefox`，18:45，`oc-cn-domain`）。依据：DoH NS `ns1-5.bytedns.com`（字节自有 DNS）实证西瓜视频主域；`bdxiguastatic.com` 资源路径 `/obj/ixigua-static/xigua_fe/xigua_video_web_pc/`（lottie 资源）与 www.ixigua.com 页 CSP `img-src` 直接引用二者互为父子域实证、urlscan 抓取 `www.ixigua.com` → `lf3-cdn-tos.bdxiguastatic.com`；RDAP 注册商 eName（易名，国内）+ NS `vip3/vip4.alidns.com`；**判据 4 字节命名族**（同 `lf3-cdn-tos` 抖音静态前缀，同组已有 `douyinstatic.com` / `iesdouyin.com`）。
    - 「ByteDance / 字节跳动」组追加 `DOMAIN-SUFFIX,usergrowth.com.cn`——`safe.usergrowth.com.cn` ×2（`firefox`，`oc-cn-domain`）。依据：站点为字节「UserGrowth 用户增长供应商平台」（北京有竹居网络技术有限公司，京ICP备18026016号-9，web 实证）；DoH NS `vip3/vip4.alidns.com` + CNAME `safe.usergrowth.com.cn.bytedns1.com`（字节 DNS）+ `kunluncan.com`；urlscan 实证该子域由 `qishui.douyin.com` 加载；`.cn` 按用户 2026-10-22 裁定归 `direct.yaml`（厂商归属优先，跟随字节组）。
    - 「国内站点 / 社区」组追加 `DOMAIN-SUFFIX,huaban.com`——`huaban.com` ×2（`firefox`，18:44，`oc-cn-domain`）。依据：花瓣网（国内 UGC 图片社区），RDAP 注册商 Alibaba Cloud Computing (Beijing) Co., Ltd.（handle 420）、注册 2003-08-22，DoH NS `vip3/vip4.alidns.com` 国内实证。
    - 「国内 CDN / 图片」组追加 3 条图片资源域：`DOMAIN-SUFFIX,hhmage.com`——`hhmage.com` ×2（`firefox`，18:45，`oc-cn-domain`）；根路径 403、TLS 证书 CN=`image.jinyingimage.com`（该域同 NS `vip7/vip8.alidns.com`）、wayback 2025-12 快照为中文宝塔默认页「恭喜，站点创建成功！」；同会话相邻请求 `bimp.hdslb.com`（B 站图片）→ 国内图片 CDN。`DOMAIN-SUFFIX,jisuimage.com`——`img.jisuimage.com` ×2（同进程，18:45，`oc-cn-domain`）；DoH NS `vip7/vip8.alidns.com`、RDAP GoDaddy 注册 2024-03-18、根路径 403 无端点、中文拼音域名 → 国内图片 CDN 杂项。`DOMAIN-SUFFIX,moduzytupian.com`——`tu.moduzytupian.com` ×2（同进程，18:45，`match Match`）；中文拼音域名（魔都资源图片），子域默认页 aaPanel「Site is created successfully!」，CNAME → `jxzykbgwebr.com` CDN，RDAP Gname.com（新加坡，华人域名商）→ 国内图片资源域。
  - **`streaming.yaml`（+1，payload 56 → 57）**：新组「海外华人影视站（2026-12-23 漏网之鱼补录）」追加 `DOMAIN-SUFFIX,iyf.tv`——`static.iyf.tv` ×2（`firefox`，18:45，`match Match`）。依据：首页 200 title「爱壹帆-海量高清视频免费在线观看」；RDAP 注册商 OVH sas 注册 2022-01-12 + CF NS `luke/teresa.ns.cloudflare.com`，无国内实证 → 海外影视站（同类 `streaming.yaml` 华视影院组）。
  - **`proxy.yaml`（+1，payload 1211 → 1212）**：「漏网之鱼（2026-12-03 补录）」组追加 `DOMAIN-SUFFIX,meshplay.net`——`cdn.meshplay.net` ×2（`firefox`，18:45，`match Match`）。依据：首页 title「Meshplay — CDN + P2P fusion delivery for video」（海外 P2P 视频分发 CDN SaaS，同会话与 `static.iyf.tv` 同秒请求，系影视站播放器所用分发域）；RDAP NameSilo 注册 2026-05-02 + CF NS `itzel/karl` → 海外服务杂项归 `proxy.yaml`。
- 未收录及原因：`onetrust.com` 主域未扩（唯一命中 `www.onetrust.com` ×1，`curl`，已由 `proxy.yaml:1056` 精确主机 `DOMAIN,www.onetrust.com` 覆盖，判据 8 精确主机 ≠ 主域覆盖；同组既有精确主机策略避免遮蔽 reject 追踪子域，沿用前轮口径）。
- 整批跳过：covered 9 主域——`qlogo.cn`（`wx.qlogo.cn` ×130，`WeChat` ×109 + `WeChatAppEx Helper` ×21，见 `wechat.yaml:10`）、`qpic.cn`（`mmbiz.qpic.cn` ×39，`WeChatAppEx Helper` ×36 + `Obsidian Helper` ×2 + `WeChat` ×1，见 `wechat.yaml:11`）、`weixinbridge.com`（`cube.weixinbridge.com` ×16，`WeChatAppEx Helper`，见 `wechat.yaml:12`）、`servicewechat.com`（主域 ×1，见 `wechat.yaml:6`）——四者均为微信系 `oc-cn-domain` 命中，规则集先于本地 yaml 匹配属预期现象；`byted-static.com`（`unpkg.byted-static.com` ×2，见 `direct.yaml:804`，12-05 轮已补录）、`ndcpp.com`（`vc-gate-edge.ndcpp.com` ×4，见 `direct.yaml:977`，12-06 轮已补录）、`cmecloud.cn`（`cmcloud-cn-east-00001.eos.central-suzhou.cmecloud.cn` ×1，`IMTransferAgent`，见 `direct.yaml:598`，12-14 轮已补录）、`ghost.org`（×2，`curl`，见 `proxy.yaml:1626`）、`ghost.io`（`ghost.io` ×1，`curl`，见 `proxy.yaml:1627`）——五者均系往轮补录规则已到位。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` / `skip` 新增均 0，本轮无新裁决项，AGENTS.md 清单无需同步）。
- 自检结果：`find_duplicates.py` 扫描 20 文件，文件内重复 0；跨文件重复 1 条 `DOMAIN-SUFFIX,ibkr.com.cn`（`direct.yaml` + `ibkr.yaml`）——**非本轮引入**，系 2026-12-03 `.cn` 域名并入 `direct.yaml` 的迁移遗留基线（12-09 起连续记录），按 skill 第 9 节保留待交互式会话定案；`yaml.safe_load` 校验 `direct.yaml`（payload 609）、`streaming.yaml`（payload 57）、`proxy.yaml`（payload 1212）均通过；`check_coverage` 复跑确认 9 新域 + `www.onetrust.com` 全部 COVERED（covered 10 / uncovered 0）。
- Git：main 提交（`direct.yaml` + `streaming.yaml` + `proxy.yaml` + `scripts/find-duplicates/duplicates.json` + `changelog.md` + `.agents/memory/2026-12-24.md`；`DUPLICATES.md` 内容未变故未入库）→ push → 校验 `0  0`。

## 2026-12-23 漏网之鱼归类：12-22 日志 3 条规则补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-12-22_10-01-36`（`clashx.log` / `clashx_core_22_10-01-57.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，4 文件；`cp -R` 自 `~/.config/clash.meta/logs` 只读复制，未 mv/rm 源目录；源目录 12-22 前缀仅此一个文件夹，cp 前 `log/clashx-meta-log/` 为空、无同名目标无套娃；`diff -rq` 确认副本与源目录完全一致）。同步准备：`git fetch` 发现 bot 提交 `b5ebdfb..4e537e6`（reject.yaml 自动合并 +759 行），`git pull --rebase` 快进后双向 `0  0`，工作区仅 `config.yaml` 未跟踪；skip-list 无 `manual` 项，`issues-domain.md` 0 项，三处一致。
- 提取量：候选 18 个（`match Match` 12 / `oc-cn-domain` 6）；主域归并 13 个；公网裸 IP 0；skip-list 命中 1（`veritaresources.com`）；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定（13 主域）：covered 9 / uncovered 4（brand-anchor 8 条：`ghost.io`、`ghost.org`、`onetrust.com`、`oath.com`）。
- 补录明细（3 条规则，1 文件）：
  - **`proxy.yaml`（+3，payload 1208 → 1211）**：
    - 既有组「漏网之鱼（2026-09-29 补录）网站功能组件（客服/合规/分析）」追加 `DOMAIN,www.onetrust.com`——`www.onetrust.com` ×1（`curl`，13:03，`match Match`）。依据：OneTrust 合规管理平台官网（首页 200 title「Responsible AI Governance & Compliance Solutions | OneTrust」），RDAP NameCheap, Inc. 注册 2004-01-12 + CF NS `bob/sharon`；同组既有 onetrust 精确主机先例（`cdn-ukwest.onetrust.com` / `geolocation.onetrust.com`），按精确主机收录以免遮蔽 reject 追踪子域；海外站点无国内实证 → `proxy.yaml`。
    - 既有组「海外站点 / 服务（2026-12-22 漏网之鱼补录）」追加 `DOMAIN-SUFFIX,ghost.org` 与 `DOMAIN,ghost.io`——`ghost.org` ×1、`ghost.io` ×1（均 `curl`，13:03，`match Match`）；首页 200 title「Ghost: The best open source blog & newsletter platform」且 `ghost.io` 最终跳转 `https://ghost.org/` 实证同源；RDAP 1API GmbH 注册 2005-06-25 + CF NS `sara/woz`；`ghost.io` 为 PSL 私有后缀不扩主域，按精确主机收录（同组 `storage.ghost.io` 先例）。
- 未收录及原因：`oath.com` 主域未扩（唯一命中 `consent.cmp.oath.com` 已由 12-22 轮精确主机规则覆盖，判据 8 精确主机≠主域）；`veritaresources.com`（×5，`curl`）已在 skip-list（已裁决无主端点，不归类）。
- 整批跳过：covered 9 主域——`qlogo.cn`（`wx.qlogo.cn` ×89，`WeChat` ×84 + `WeChatAppEx Helper` ×5，见 `wechat.yaml:10`）、`qpic.cn`（`mmbiz.qpic.cn` ×15，见 `wechat.yaml:11`）、`weixin.com`（`shortcloud.weixin.com` ×4，见 `wechat.yaml:4`）、`weixinbridge.com`（`cube.weixinbridge.com` ×2，见 `wechat.yaml:12`）、`servicewechat.com`（主域 ×3 + `res.servicewechat.com` ×1，见 `wechat.yaml:6`）——微信系均为 `oc-cn-domain` 命中，规则集先于本地 yaml 匹配属预期现象；`vlsi.kr`（`www.vlsi.kr` ×3 + `vlsi.kr` ×1，见 `proxy.yaml:1609`）、`aplsconnect.com`（主域 + `www.` ×1，见 `proxy.yaml:1613`）、`imagedelivery.net`（×1，见 `proxy.yaml:165`）、`smartphoneaisettlement.com`（`www.` ×1，见 `proxy.yaml:1614`）——四者均系 12-22 轮补录后本机自查 `curl` 回放，规则已到位。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` / `skip` 新增均 0，本轮无新裁决项，AGENTS.md 清单无需同步）。
- 自检结果：`find_duplicates.py` 扫描 20 文件，文件内重复 0；跨文件重复 1 条 `DOMAIN-SUFFIX,ibkr.com.cn`（`direct.yaml` + `ibkr.yaml`）——**非本轮引入**，系 2026-12-03 `.cn` 域名并入 `direct.yaml` 的迁移遗留基线（12-09 起连续记录），按 skill 第 9 节保留待交互式会话定案；`yaml.safe_load` 校验 `proxy.yaml`（payload 1211）通过；`check_coverage` 复跑确认 `ghost.org` / `ghost.io` / `www.onetrust.com` 均已 COVERED（covered 3 / uncovered 0）。
- Git：main 提交（`proxy.yaml` + `scripts/find-duplicates/duplicates.json` + `changelog.md` + `.agents/memory/2026-12-23.md`；`DUPLICATES.md` 内容未变故未入库）→ push → 校验 `0  0`。

## 2026-12-22 漏网之鱼归类：12-21 日志 10 条规则补录 + 1 无主端点裁决（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-12-21_09-04-52`（4 个日志文件：`clashx.log` / `clashx_core_21_09-05-05.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`；`cp -R` 自 `~/.config/clash.meta/logs` 只读复制，未 mv/rm 源目录；cp 前确认 `log/clashx-meta-log/` 为空、源目录 12-21 前缀仅此一个文件夹，无同名目标、无套娃）。同步准备：`git fetch origin` 无新远程提交，双向 `0  0`；工作区仅 `config.yaml` 与上轮遗留未跟踪 `.agents/memory/2026-12-21.md`（本轮随提交入库）；skip-list 无 `manual` 项，`issues-domain.md` 0 项，三处一致。
- 提取量：候选 18 个（`match Match` 12 / `oc-cn-domain` 6）；主域归并 16 个；公网裸 IP 0；skip-list 命中 0；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定（16 主域）：covered 5 / uncovered 11（brand-anchor 3 条：`ghost.io` ×1、`onetrust.com` ×2，锚点系同标签子域/精确主机，按具体主机处理；`veritaresources.com` 无锚点）。
- 补录明细（10 条规则，1 文件）：
  - **`proxy.yaml`（+10，payload 1198 → 1208）**：
    - 既有组「漏网之鱼（2026-12-03 补录）」追加 `DOMAIN-SUFFIX,brightcovecdn.com`——`fastly-signed-us-east-1-prod.brightcovecdn.com` ×6（Google Chrome for Testing Helper，21:07，`match Match`；同批 `edge.api.brightcove.com` 走规则集）。依据：**判据 2 同厂商兄弟域**，同组已有 `brightcove.com` + `boltdns.net`（Brightcove 主域与 CDN 成对，12-03 轮同批收录）；DoH CNAME `dualstack.brightcove.map.fastly.net`，RDAP Amazon Registrar + NS 四段 AWSDNS。
    - 既有组「CF」追加 `DOMAIN-SUFFIX,imagedelivery.net`——`imagedelivery.net` ×6（`firefox`，16:50，`match Match`）。依据：**判据 2 同厂商兄弟域**，CF 组已含 `cloudflare.com` / `.dev` / `.net`；Cloudflare 官方文档实证 `imagedelivery.net` 为 Cloudflare Images 共享交付域；DoH NS `dee/kipp.ns.cloudflare.com`。
    - 既有组「漏网之鱼（2026-09-29 补录）网站功能组件」追加 2 条精确主机：`DOMAIN,geolocation.onetrust.com`（`geolocation.onetrust.com` ×2，`firefox`，20:01，`match Match`；同组已有 `cdn-ukwest.onetrust.com` / `privacyportal-uk.onetrust.com` 精确主机先例，避免遮蔽 reject 追踪子域；RDAP NameCheap + CF NS `bob/sharon`，首页 OneTrust 合规组件 title 实证）；`DOMAIN,consent.cmp.oath.com`（`consent.cmp.oath.com` ×2，21:07，`match Match`；Yahoo/Oath（Verizon Media）同意管理平台 CMP，DoH NS `ns1-5.yahoo.com` + `foundationdns`，RDAP MarkMonitor 注册 1996；同组既有 CMP 精确主机先例 `cdn.cookielaw.org` / `cmp.osano.com`）。
    - 新组「海外站点 / 服务（2026-12-22 漏网之鱼补录）」追加 6 条：
      - `DOMAIN-SUFFIX,vlsi.kr`——`www.vlsi.kr` ×6 + `vlsi.kr`（Google Chrome for Testing Helper (Aperitif)，21:11，`match Match`）。依据：首页 title「반도체 설계·산업 인사이트 | VLSI Korea」（韩国半导体产业媒体，Ghost 博客）；DoH NS `rodrigo/vera.ns.cloudflare.com`，RDAP 空；无国内实证 → 按 2026-10-28 用户裁定「无国内实证的海外公司杂项 → `proxy.yaml`」。
      - `DOMAIN-SUFFIX,vlsi-engage-static.pages.dev`——`vlsi-engage-static.pages.dev` ×8（同进程，21:11，`match Match`），VLSI Korea 静态资源域。`pages.dev` 为 Cloudflare 公共后缀（PSL）不可加主域规则，按具体子域收录（同 workers.dev 先例；`vlsi-mor-bridge.vercel.app` 已由外部规则集覆盖同批佐证）。
      - `DOMAIN,storage.ghost.io`——`storage.ghost.io` ×2（同进程，21:11，`match Match`），vlsi.kr 首页图片路径实证（`storage.ghost.io/c/.../2026/12/...`）；`ghost.io` 为 PSL 私有后缀，不扩主域，按精确主机收录（先例 `claude.yaml:17` `DOMAIN,anthropic-com.ghost.io`）。
      - `DOMAIN-SUFFIX,pure.cloud`——`apps.usw2.pure.cloud` ×2 + `api-cdn.usw2.pure.cloud` ×2（`firefox`，16:50，`match Match`）。依据：Genesys Cloud（原 PureCloud）客服云平台（AWS usw2 区域，web 实证）；DoH NS 四段 awsdns，RDAP 空；海外 SaaS 杂项 → `proxy.yaml`。
      - `DOMAIN-SUFFIX,aplsconnect.com`——`aplsconnect.com` ×2（`firefox`，16:50，`match Match`）。依据：Apple Intelligence/Siri $250M 集体诉讼**官方索赔门户**（web 实证），RDAP Key-Systems GmbH + CF NS `anuj/bingo`，注册 2026-09-09；海外站点无国内实证 → `proxy.yaml`。
      - `DOMAIN-SUFFIX,smartphoneaisettlement.com`——`www.smartphoneaisettlement.com` ×2（`firefox`，16:50，`t.co` 链接进入，`match Match`）。依据：同 Apple Siri 集体诉讼官方索赔站（web 实证 Official claim site），RDAP Key-Systems GmbH + CF NS `anuj/bingo`，注册 2026-04-08；海外站点 → `proxy.yaml`。
- 未收录及原因：`veritaresources.com`（×2，`firefox`，16:50，`match Match`）——**无主端点，不归类**：RDAP Key-Systems GmbH 注册 2026-07-28 + CF NS `sergi/zoe` + 无注册人实体；首页仅 `<title>Verita Resources</title>` 居中占位页（无内容，仅 favicon）；仅浏览器进程无产品指向。同 proigor/antpeak/zorvian 特征，已同步追加 skip-list（`skip` 模式），不进 `issues-domain.md`。分类依据「广告/追踪 0、伪域名/探针 0、公网裸 IP 0」。
- 整批跳过：covered 5 主域——`qlogo.cn`（`wx.qlogo.cn` ×76，`WeChat` ×72 + `WeChatAppEx Helper` ×4，见 `wechat.yaml:10`）、`qpic.cn`（`mmbiz.qpic.cn` ×28 + `mmecoa.qpic.cn` ×8，见 `wechat.yaml:11`）、`weixinbridge.com`（`cube.weixinbridge.com` ×12，见 `wechat.yaml:12`）、`weixin.com`（`shortcloud.weixin.com` ×9，见 `wechat.yaml:4`）、`servicewechat.com`（主域 ×1，见 `wechat.yaml:6`）——五者均为微信系 `oc-cn-domain` 命中，规则集先于本地 yaml 匹配属预期现象。
- 待人工确认：无新增 manual 项（`issues-domain.md` 维持 0 项）；skip-list 新增 `skip` 1 项 `veritaresources.com`（AGENTS.md 已裁决清单同步延后至交互式会话）。
- 自检结果：`find_duplicates.py` 扫描 20 文件，文件内重复 0；跨文件重复 1 条 `DOMAIN-SUFFIX,ibkr.com.cn`（`direct.yaml` + `ibkr.yaml`）——**非本轮引入**，系既有迁移遗留基线（12-09 起连续记录），按 skill 第 9 节保留待交互式会话定案；`yaml.safe_load` 校验 `proxy.yaml`（payload 1208）通过；`check_coverage` 复跑确认本轮 10 域全部 COVERED（`ghost.io` / `oath.com` / `onetrust.com` 主域仍 UNCOVERED 属精确主机规则预期；`pages.dev` 为 PSL 不扩）。
- Git：main 提交（`proxy.yaml` + skip-list.txt + `scripts/find-duplicates/duplicates.json` + `changelog.md` + `.agents/memory/2026-12-21.md` + `.agents/memory/2026-12-22.md`；`DUPLICATES.md` 内容未变故未入库）→ push → 校验 `0  0`。

## 2026-12-20 漏网之鱼归类：12-19 日志 4 条规则补录（自动化轮）

- 数据来源：`~/.config/clash.meta/logs/2026-12-18_23-50-24`（6 个日志文件：`clashx.log` / `clashx_core_19_07-38-16.log` / `clashx_core_19_07-41-51.log` / `clashx_core_19_19-34-21.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`）。12-19 轮 cp 的静态快照只到 12-19 13:00，而该文件夹在 12-19 全天续写至 23:17:59（`clashx.log` 行数 155 → 181、新增 `clashx_core_19_19-34-21.log`），故本轮 `cp -R` 全量重取至 `log/clashx-meta-log/2026-12-18_23-50-24`（cp 前 `log/clashx-meta-log/` 为空、无同名目标、无套娃；未 mv/rm 源目录），`diff -rq` 确认副本与源目录 6 文件完全一致。源目录无 12-19 前缀文件夹（app 跨日续写同一文件夹）。同步准备：`git fetch` 发现 bot 提交 `c1e48aa..32bcd71`（reject.yaml 自动合并 +391 行），`git pull --rebase` 快进后双向 `0  0`，工作区仅 `config.yaml` 与 `.agents/memory/2026-12-19.md` 未跟踪；skip-list 无 `manual` 项，`issues-domain.md` 0 项，三处一致。
- 提取量：候选 13 个（`match Match` 3 / `oc-cn-domain` 10）；主域归并后 11 个；公网裸 IP 0；skip-list 命中 0；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定（11 主域）：covered 8 / uncovered 4（brand-anchor 1 主域 `vk.ru` → `vk.com` @ proxy.yaml:1175）。
- 补录明细（4 条规则，2 文件）：
  - **`direct.yaml`（+1，payload 601 → 602）**：「国内 CDN / 图片」组追加 `DOMAIN-SUFFIX,smtcdns.net`——`cff7ab5b317a75242a21fe2ad6da0315.h2.smtcdns.net` ×2（`firefox`，20:55，`oc-cn-domain` 走 DIRECT）。依据：RDAP 注册商 MarkMonitor Information Technology (Shanghai) Co., Ltd.（handle 3838）、registrant CN / 广东、注册 2017-04-17、NS ns1-5.smtcdns.net 自建；同会话相邻请求为 `api.live.bilibili.com` / `d1--cn-gotcha204b.bilivideo.com`（视频 CDN）；web 实证 `v.smtcdns.net` 为腾讯视频 CDN、`smtcdns.net` 亦见于国内直连规则清单；首页 502 无端点（CDN 域）；按「国内 CDN 杂项 → direct.yaml」定案。
  - **`proxy.yaml`（+3，payload 1195 → 1198）**：「漏网之鱼（2026-11-05 补录）海外杂项」组（已含 `vk.com`）追加三域：
    - `DOMAIN-SUFFIX,vk.ru`——`vk.ru` ×1（`firefox`，17:16，`match Match` 走美国节点）。依据：判据 1 同标签 TLD 变体（库内 `vk.com` @ proxy.yaml:1175，标签逐字符相同）；DoH NS ns1-4.vk.ru、A 记录 6 个，VK 俄罗斯社交平台官方 .ru 主域。
    - `DOMAIN-SUFFIX,userapi.com`——`psv4.userapi.com` ×2（`firefox`，17:16 / 17:19，`match Match`）。依据：判据 2 同厂商兄弟域——DoH NS ns1-4.vkontakte.ru（VK 自有 DNS），RDAP 注册商 RU-CENTER 注册 2008-09-24；VK 图片 CDN 域。
    - `DOMAIN-SUFFIX,vkuserphoto.ru`——`psv4.vkuserphoto.ru` ×2（`firefox`，17:16 / 17:19，`match Match`）。依据：判据 2 同厂商兄弟域——DoH NS ns1-4.vkontakte.ru，与 `userapi.com` 同一对 psv4 图片 CDN（RDAP 404，.ru 无 RDAP 服务，NS 实证足够）。
- 未收录及原因：无。无主端点 0、广告/追踪 0、伪域名/探针 0、公网裸 IP 0。
- 整批跳过：covered 8 主域——`qlogo.cn`（`wx.qlogo.cn` ×167，`WeChat` ×142 + `WeChatAppEx Helper` ×25，见 `wechat.yaml:10`）、`qpic.cn`（`mmbiz.qpic.cn` ×40 + `mmecoa.qpic.cn` ×3，见 `wechat.yaml:11`）、`weixinbridge.com`（`cube.weixinbridge.com` ×18，见 `wechat.yaml:12`）、`weixin.com`（`shortcloud.weixin.com` ×10，见 `wechat.yaml:4`）、`wechat.com`（`mmhead.c2c.wechat.com` ×2，见 `wechat.yaml:5`）、`servicewechat.com`（主域 ×1，见 `wechat.yaml:6`）、`wechatpay.cn`（`short.snspay.wechatpay.cn` ×1，见 `wechat.yaml:15`）——七者均为微信系 `oc-cn-domain` 命中，规则集先于本地 yaml 匹配属预期现象；`ndcpp.com`（`vc-gate-edge.ndcpp.com` ×4，`firefox`，见 `direct.yaml:949`，12-06 轮已补录）。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` / `skip` 新增均 0，本轮无新裁决项，AGENTS.md 清单无需同步）。
- 自检结果：`find_duplicates.py` 扫描 20 文件，文件内重复 0；跨文件重复 1 条 `DOMAIN-SUFFIX,ibkr.com.cn`（`direct.yaml` + `ibkr.yaml`）——**非本轮引入**，系 2026-12-03 `.cn` 域名并入 `direct.yaml` 的迁移遗留基线（12-09 起连续记录），按 skill 第 9 节保留待交互式会话定案；`yaml.safe_load` 校验 `direct.yaml`（payload 602）、`proxy.yaml`（payload 1198）均通过；`check_coverage` 复跑确认四域均已 COVERED。
- Git：main 提交（`direct.yaml` + `proxy.yaml` + `scripts/find-duplicates/duplicates.json` + `changelog.md` + `.agents/memory/2026-12-20.md`；`DUPLICATES.md` 内容未变故未入库）→ push → 校验 `0  0`。

## 2026-12-18 漏网之鱼归类：12-17 日志 2 条规则补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-12-17_08-56-59`（`clashx.log` / `clashx_core_17_08-57-12.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，`cp -R` 自 `~/.config/clash.meta/logs` 只读复制，未 mv/rm 源目录；源目录 12-17 前缀仅此一个文件夹，仓库 `log/clashx-meta-log/` 侧此前为空，cp 前确认无同名目标、无套娃）。`diff -rq` 确认副本与源目录 4 文件完全一致。同步准备：`git fetch` 发现 bot 提交 `a0e6859..92e44bd`（2 个 reject.yaml 自动合并提交），`git pull --rebase` 快进后双向 `0  0`，工作区仅 `config.yaml` 未跟踪（未跟踪不影响）；skip-list 无 `manual` 项，`issues-domain.md` 0 项，三处一致。
- 提取量：候选 11 个（`match Match` 2 / `oc-cn-domain` 9）；主域归并后 9 个；公网裸 IP 0；skip-list 命中 0；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定（9 主域）：covered 7 / uncovered 2（brand-anchor 1 主域 `nic.tech` 13 条锚点）。
- 补录明细（2 条规则，1 文件）：
  - **`direct.yaml`（+2，payload 599 → 601）**：
    - 「域名查询 / RDAP（2026-11-28 漏网之鱼补录）」组追加 `DOMAIN,rdap.nic.tech`——`rdap.nic.tech` ×1（`curl`，`match Match`）。依据：判据 1 同标签 TLD 变体，同族已有 `rdap.nic.download` / `.me` / `.co` / `.fit` / `.ms` 精确主机规则；`.tech` 注册局 RDAP 端点，agent 自用查询（AGENTS.md 已裁决先例：agent 自用查询端点 → direct.yaml「域名查询 / RDAP」组）；用精确 `DOMAIN` 而非后缀，避免覆盖他人 `*.nic.tech`。
    - 「国内教育网」组追加 `DOMAIN-SUFFIX,chinesetest.cn`——`www.chinesetest.cn` ×2（`firefox`，`oc-cn-domain`）。依据：`.cn` 域名按用户 2026-10-22 裁定全部归 `direct.yaml`；DoH NS `vip3/vip4.alidns.com`（阿里云 DNS）国内实证；站点为汉语考试服务网（HSK 官方报名）。
- 未收录及原因：无。无主端点 0、广告/追踪 0、伪域名/探针 0、公网裸 IP 0。
- 整批跳过：covered 7 主域——`qlogo.cn`（`wx.qlogo.cn` ×133，`WeChat` ×127 + `WeChatAppEx Helper` ×6，见 `wechat.yaml:10`）、`qpic.cn`（`mmecoa.qpic.cn` ×36 + `mmbiz.qpic.cn` ×13 + `wxpay.qpic.cn` ×2，见 `wechat.yaml:11`）、`wechat.com`（`mmhead.c2c.wechat.com` ×8，见 `wechat.yaml:5`）、`weixinbridge.com`（`cube.weixinbridge.com` ×2，见 `wechat.yaml:12`）、`servicewechat.com`（主域 ×1，见 `wechat.yaml:6`）——五者均为微信系 `oc-cn-domain` 命中，规则集先于本地 yaml 匹配属预期现象；`cmecloud.cn`（`cmcloud-cn-east-00001.eos.central-suzhou.cmecloud.cn` ×4，`IMTransferAgent`，见 `direct.yaml:593`，12-14 轮已补录中国移动组）；`alphapilot.tech`（主域 ×3，`curl`，见 `proxy.yaml:1574`，12-16 轮已补录，系本机自查脚本回放，规则已到位）。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` / `skip` 新增均 0，本轮无新裁决项，AGENTS.md 清单无需同步）。
- 自检结果：`find_duplicates.py` 扫描 20 文件，文件内重复 0；跨文件重复 1 条 `DOMAIN-SUFFIX,ibkr.com.cn`（`direct.yaml` + `ibkr.yaml`）——**非本轮引入**，系 2026-12-03 `.cn` 域名并入 `direct.yaml` 的迁移遗留基线（12-09 起连续记录），按 skill 第 9 节保留待交互式会话定案；`yaml.safe_load` 校验 `direct.yaml`（payload 601）通过；`check_coverage` 复跑确认 `chinesetest.cn` / `rdap.nic.tech` 均已 COVERED。
- Git：main 提交（`direct.yaml` + `scripts/find-duplicates/duplicates.json` + `changelog.md` + `.agents/memory/2026-12-18.md`；`DUPLICATES.md` 内容未变故未入库）→ push → 校验 `0  0`。

## 2026-12-17 漏网之鱼归类：12-16 日志 1 条规则补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-12-16_08-35-35`（`clashx.log` / `clashx_core_16_08-35-48.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，`cp -R` 自 `~/.config/clash.meta/logs` 只读复制，未 mv/rm 源目录；源目录 12-16 前缀仅此一个文件夹，仓库 `log/clashx-meta-log/` 侧此前仅有 `.DS_Store`，cp 前确认无同名目标、无套娃）。`diff -rq` 确认仓库副本与源目录 4 文件完全一致。同步准备：首次 `git fetch` 报 `LibreSSL SSL_connect: SSL_ERROR_SYSCALL in connection to github.com:443`，按 skill 第 15 节诊断——7893 端口 `nc -z` 通、`curl -x 127.0.0.1:7893 https://github.com/heximao/clash-proxy.git/info/refs?service=git-upload-pack` 返回 000，Clash API 查 `Github` 组当前节点「日本_自动回退」，但隔约 1 分钟后直接重测同一 URL 即返回 200，`git fetch` / `git pull --rebase` 随即成功（**未切节点**，无需收尾切回），快进 bot 提交 `26f8b07`（reject.yaml 自动合并 +365 行）后双向 `0  0`，工作区仅 `config.yaml` 未跟踪（未跟踪不影响）；skip-list 无 `manual` 项，`issues-domain.md` 0 项，三处一致。
- 提取量：候选 12 个（`match Match` 4 / `oc-cn-domain` 8）；主域归并后 10 个；公网裸 IP 0；skip-list 命中 0；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定（10 主域）：covered 9 / uncovered 1（brand-anchor 0）。
- 补录明细（1 条规则，1 文件）：
  - **`proxy.yaml`（+1，payload 1194 → 1195）**：新组「海外站点 / 服务（2026-12-16 漏网之鱼补录）」追加 `DOMAIN-SUFFIX,alphapilot.tech`——`p.alphapilot.tech` ×12（firefox ×10，19:40-22:32）+ `alphapilot.tech` ×2（firefox），`match Match`。依据：AlphaPilot 为海外 AI 交易策略构建 / 回测 SaaS（首页 200 title「AlphaPilot | AI Trading Strategy Builder & Backtesting」，文案覆盖美股与加密策略）；RDAP（`rdap.radix.host`，.tech 注册局；`rdap.org` 该轮返回 000 / identitydigital 返回 404）注册商 GoDaddy.com, LLC（handle 146）+ NS `rayden.ns.cloudflare.com` / `sloan.ns.cloudflare.com`，注册 2024-06-28、到期 2027-06-28；DoH 显示 `p.` 子域 CNAME → `3729c26ec024f4415ed6.cf-prod-us-proxy.proxyhog.com`（Cloudflare 代理，无国内 CNAME/NS 痕迹），无国内实证；同类先例 `stockanalysis.com` / `tipranks.com` / `gurufocus.com`（`proxy.yaml` 已落盘的海外投资数据 / 分析站）；依 2026-10-28 用户裁定「无国内实证的海外公司杂项 → `proxy.yaml`」（不新建厂商文件）。
- 未收录及原因：无。无主端点 0、广告/追踪 0、伪域名/探针 0、公网裸 IP 0。
- 整批跳过：covered 9 主域——`qlogo.cn`（`wx.qlogo.cn` ×74，`WeChat` ×69 + `WeChatAppEx Helper` ×5，见 `wechat.yaml:10`）、`qpic.cn`（`mmbiz.qpic.cn` ×26 + `wework.qpic.cn` ×1，见 `wechat.yaml:11`）、`weixinbridge.com`（`cube.weixinbridge.com` ×6，见 `wechat.yaml:12`）、`wechat.com`（`mmhead.c2c.wechat.com` ×2，见 `wechat.yaml:5`）、`servicewechat.com`（主域 ×1，见 `wechat.yaml:6`）、`weixin.com`（`shortcloud.weixin.com` ×1，见 `wechat.yaml:4`）——六者均为微信系 `oc-cn-domain` 命中，规则集先于本地 yaml 匹配属预期现象；`cmecloud.cn`（`cmcloud-cn-east-00001.eos.central-suzhou.cmecloud.cn` ×2，`IMTransferAgent`，见 `direct.yaml:593`，12-14 轮已补录中国移动组）；`benzinga.com`（`www.benzinga.com` ×2，`curl`，见 `proxy.yaml:533`）与 `gurufocus.com`（`www.gurufocus.com` ×2，`curl`，见 `proxy.yaml:1564`）系 12-15 轮已补录后的本机自查脚本回放，规则已到位。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` / `skip` 新增均 0，本轮无新裁决项，AGENTS.md 清单无需同步）。
- 自检结果：`find_duplicates.py` 扫描 20 文件，文件内重复 0；跨文件重复 1 条 `DOMAIN-SUFFIX,ibkr.com.cn`（`direct.yaml` + `ibkr.yaml`）——**非本轮引入**，系 2026-12-03 `.cn` 域名并入 `direct.yaml` 的迁移遗留基线（12-09 起连续记录），按 skill 第 9 节保留待交互式会话定案；`yaml.safe_load` 校验 `proxy.yaml`（payload 1195）通过；`check_coverage` 复跑确认 `alphapilot.tech` 已 COVERED（covered 1 / uncovered 0）。
- Git：main 提交（`proxy.yaml` + `scripts/find-duplicates/duplicates.json` + `changelog.md` + `.agents/memory/2026-12-17.md`；`DUPLICATES.md` 内容未变故未入库）→ push → 校验 `0  0`。

## 2026-12-16 漏网之鱼归类：12-15 日志 2 条规则补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-12-15_08-04-36`（`clashx.log` / `clashx_core_15_08-04-49.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，`cp -R` 自 `~/.config/clash.meta/logs` 只读复制，未 mv/rm 源目录；源目录 12-15 前缀仅此一个文件夹，仓库 `log/clashx-meta-log/` 侧此前为空，cp 前确认无同名目标、无套娃）。`diff -rq` 确认仓库副本与源目录 4 文件完全一致。同步准备：`git fetch` 发现 bot 提交 `b314f38`（reject.yaml 自动合并 +5100 行），`git pull --rebase` 快进后双向 `0  0`，工作区仅 `config.yaml` 未跟踪（未跟踪不影响）；skip-list 无 `manual` 项，`issues-domain.md` 0 项，三处一致。本轮同步准备阶段 fetch / pull 正常，push 阶段触发 Clash 节点切换（见下条修正补记）。
- 提取量：候选 7 个（`match Match` 2 / `oc-cn-domain` 5）；主域归并后 6 个；公网裸 IP 0；skip-list 命中 0；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定（6 主域）：covered 4 / uncovered 2（brand-anchor 0）。
- 补录明细（2 条规则，1 文件）：
  - **`proxy.yaml`（+2，payload 1192 → 1194）**：
    - 既有组「媒体 / 新闻 / 出版（原「Top blocked sites」组，2026-10-28 拆分）」按字母序追加 `DOMAIN-SUFFIX,benzinga.com`——`www.benzinga.com` ×4（`Google Chrome for Testing Helper (Aperitif)`，`match Match`，21:10）。依据：Benzinga 为美国财经新闻 / 行情媒体，**同组既有财经媒体先例** `bloomberg.com` / `marketwatch.com` / `reuters.com` / `wsj.com`；RDAP（`rdap.org`）注册商 NameCheap, Inc. + NS 四段 `AWSDNS`（注册 2009-05-18），无国内实证；直连 403、走代理为 Cloudflare 挑战页 → 需代理，归 `proxy.yaml` 同类分组。
    - 新组「海外站点 / 服务（2026-12-15 漏网之鱼补录）」追加 `DOMAIN-SUFFIX,gurufocus.com`——`www.gurufocus.com` ×4（同进程，`match Match`，21:13）。依据：GuruFocus 为美股价值投资数据 / 分析平台（海外 SaaS），**同类先例** `stockanalysis.com` / `tipranks.com`（`proxy.yaml` 已落盘的海外投资数据站）；RDAP 注册商 Tucows Domains Inc. + NS `FAY` / `PETE.NS.CLOUDFLARE.COM`（注册 2004-12-11），无国内实证；直连 403、首页走代理为 CF 挑战页 → 依 2026-10-28 用户裁定「无国内实证的海外公司杂项 → `proxy.yaml`」，不新建厂商文件。
- 未收录及原因：无。无主端点 0、广告/追踪 0、伪域名/探针 0、公网裸 IP 0。
- 整批跳过：covered 4 主域——`qlogo.cn`（`wx.qlogo.cn` ×46，`WeChat` ×45 + `WeChatAppEx Helper` ×1，见 `wechat.yaml:10`）、`qpic.cn`（`mmbiz.qpic.cn` ×4、`mmecoa.qpic.cn` ×2，见 `wechat.yaml:11`）、`servicewechat.com`（主域 ×1，`WeChatAppEx Helper`，见 `wechat.yaml:6`）、`cmecloud.cn`（×1，进程 `curl`，见 `direct.yaml:593`，系上一轮 12-14 补录中国移动组）。前三者为微信系 `oc-cn-domain` 命中，规则集先于本地 yaml 匹配属预期现象；`cmecloud.cn` 为本机自查脚本回放，规则已到位。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` / `skip` 新增均 0，本轮无新裁决项，AGENTS.md 清单无需同步）。
- 自检结果：`find_duplicates.py` 扫描 20 文件，文件内重复 0；跨文件重复 1 条 `DOMAIN-SUFFIX,ibkr.com.cn`（`direct.yaml` + `ibkr.yaml`）——**非本轮引入**，系 2026-12-03 `.cn` 域名并入 `direct.yaml` 的迁移遗留基线（12-09 起连续记录），按 skill 第 9 节保留待交互式会话定案；`yaml.safe_load` 校验 `proxy.yaml`（payload 1194）通过；`check_coverage` 复跑确认 `benzinga.com`（`proxy.yaml:533`）/ `gurufocus.com`（`proxy.yaml:1564`）均已 COVERED（covered 2 / uncovered 0）。
- Git：main 提交（`proxy.yaml` + `scripts/find-duplicates/duplicates.json` + `changelog.md` + `.agents/memory/2026-12-16.md`；`DUPLICATES.md` 内容未变故未入库）→ push → 校验 `0  0`。
- 修正补记（2026-12-16 同轮）：首推前 `git fetch` 报 `LibreSSL SSL_connect: SSL_ERROR_SYSCALL`，按 skill 第 15 节诊断——7893 端口通、`rdap.org`（302）/`cdn.jsdelivr.net`（200）走同一代理正常，`curl -x 127.0.0.1:7893 https://github.com/heximao/clash-proxy.git/info/refs?service=git-upload-pack` 返回 000，Clash API 显示 `Github` 组当前节点「日本_自动回退」对 github.com 测速 `Timeout`（「香港自动」1372ms / `PROXY` 528ms）→ 节点级问题；`PUT /proxies/Github` 临时切到 `PROXY`（204）后 fetch/push 立即恢复，本轮全部 git 操作完成后已切回原节点「日本_自动回退」。首次提交 `5371001` 已推送后才发现该条原写「无需切 Clash 节点」与实际不符，故同轮新建修正提交更新本条与本轮 memory 日志（不改写已推送的 `5371001`，无 force push）。

## 2026-12-15 漏网之鱼归类：12-14 日志 3 条规则补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-12-14_07-37-10`（`clashx.log` / `clashx_core_14_16-00-43.log` / `clashx_core_14_16-03-39.log` / `clashx_core_14_16-06-54.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，`cp -R` 自 `~/.config/clash.meta/logs` 只读复制，未 mv/rm 源目录；源目录 12-14 前缀仅此一个文件夹，仓库 `log/clashx-meta-log/` 侧此前为空，cp 前确认无同名目标、无套娃）。`diff -rq` 确认仓库副本与源目录 6 文件完全一致。同步准备：首次 `git fetch` 报 `LibreSSL SSL_connect: SSL_ERROR_SYSCALL`，按 skill 第 15 节诊断——7893 端口 `nc -z` 通、`cdn.jsdelivr.net` 走同一代理 200，Clash API 查 `Github` 组当前节点「日本_自动回退」测速 775ms（香港自动 375ms / 美国自动 539ms / PROXY 554ms），重试 `git pull` 仍报同错，遂临时切换到「香港自动」（`PUT /proxies/Github` 返回 204），`git pull --rebase` 立即成功，快进 bot 提交 `a2beaf9`（reject.yaml 自动合并 +365 行）后双向 `0  0`；本轮全部 git 操作完成后已切回原节点「日本_自动回退」；工作区仅 `config.yaml` 未跟踪（未跟踪不影响）；skip-list 无 `manual` 项，`issues-domain.md` 0 项，三处一致。
- 提取量：候选 15 个（`match Match` 0 / `oc-cn-domain` 15）；主域归并后 8 个；公网裸 IP 0；skip-list 命中 0；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定（8 主域）：covered 5 / uncovered 3（brand-anchor 0）。
- 补录明细（3 条规则，1 文件）：
  - **`direct.yaml`（+3，payload 596 → 599）**：
    - 「国内房产 / 家居 / 生活服务（2026-12-05 漏网之鱼补录）」组追加 `DOMAIN-SUFFIX,wellcee.com`——`hp.wellcee.com` ×6 + `www.wellcee.com` ×4 + `qnimg1.wellcee.com` ×4 + `hv.wellcee.com` ×2 + `upp.wellcee.com` ×2（均 `WeChatAppEx Helper`，`oc-cn-domain`）。依据：RDAP（`rdap.org`）注册商 Alibaba Cloud Computing (Beijing)（handle 420）+ NS `DNS9/DNS10.HICHINA.COM`；DoH 显示 CNAME → `alb-sek500z679ucqyo5rv.cn-beijing.aliyuncsslb.com`（阿里云北京 ALB）；HTTP 200 title「Wellcee | Find Your Place Anywhere in the World」（唯家租房，国内平台）→ 国内服务归 `direct.yaml`。
    - 「中国移动」组追加 `DOMAIN-SUFFIX,cmecloud.cn`——`cmcloud-cn-east-00001.eos.central-suzhou.cmecloud.cn` ×4（`IMTransferAgent`，`oc-cn-domain`）。依据：`.cn` 域名按用户 2026-10-22 裁定全部归 `direct.yaml`；DoH NS `vip5/vip6.cmedns.com`（中移云解析）；子域 `eos.central-suzhou` 为移动云（China Mobile Ecloud）对象存储端点 → 按 AGENTS.md「中国移动系 → direct.yaml 中国移动组」并入该组。
    - 「腾讯云（2026-10-02 漏网之鱼补录）」组追加 `DOMAIN-SUFFIX,my-imcloud.com`——`1600027668w4c.my-imcloud.com` ×4（`WeChatAppEx Helper`，`oc-cn-domain`）。依据：RDAP（`rdap.org`）注册商 DNSPod, Inc.（handle 1697）+ NS `NS3/NS4.DNSV5.COM`（腾讯云 DNSPod）；子域格式 `${SDKAppID}w4c.my-imcloud.com` 与腾讯云即时通信 IM 官方文档「微信小程序域名配置」的 IM 独立域名完全一致 → 腾讯云 IM 服务，归 `direct.yaml` 腾讯云组。
- 未收录及原因：无。无主端点 0、广告/追踪 0、伪域名/探针 0、公网裸 IP 0。
- 整批跳过：covered 5 主域，全部为微信系 `oc-cn-domain` 命中——`qlogo.cn`（`wx.qlogo.cn` ×67）、`qpic.cn`（`mmecoa.qpic.cn` ×34、`mmbiz.qpic.cn` ×27、`mapstyle.qpic.cn` ×2）、`servicewechat.com`（主域 ×4 + `sh.` ×2）、`weixinbridge.com`（`cube.` ×5）、`weixin.com`（`shortcloud.` ×2），分别见 `wechat.yaml:10` / `:11` / `:6` / `:12` / `:4`；进程 `WeChat` / `WeChatAppEx Helper`，规则集先于本地 yaml 匹配属预期现象。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` / `skip` 新增均 0，本轮无新裁决项，AGENTS.md 清单无需同步）。
- 自检结果：`find_duplicates.py` 扫描 20 文件，文件内重复 0；跨文件重复 1 条 `DOMAIN-SUFFIX,ibkr.com.cn`（`direct.yaml` + `ibkr.yaml`）——**非本轮引入**，系 2026-12-03 `.cn` 域名并入 `direct.yaml` 的迁移遗留基线（12-09 起连续记录），按 skill 第 9 节保留待交互式会话定案；`yaml.safe_load` 校验 `direct.yaml`（payload 599）通过；`check_coverage` 复跑确认 `wellcee.com` / `cmecloud.cn` / `my-imcloud.com` 均已 COVERED（covered 3 / uncovered 0）。
- Git：main 提交（`direct.yaml` + `scripts/find-duplicates/duplicates.json` + `changelog.md` + `.agents/memory/2026-12-15.md`；`DUPLICATES.md` 内容未变故未入库）→ push → 校验 `0  0`。

## 2026-12-14 漏网之鱼归类：12-13 日志 2 条规则补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-12-13_08-33-03`（`clashx.log` / `clashx_core_13_08-33-16.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，`cp -R` 自 `~/.config/clash.meta/logs` 只读复制，未 mv/rm 源目录；源目录 12-13 前缀仅此一个文件夹，仓库 `log/clashx-meta-log/` 侧此前为空，cp 前确认无同名目标、无套娃）。`diff -rq` 确认仓库副本与源目录 4 文件完全一致。同步准备：`git fetch` 发现 bot 提交 `5deaeed`（reject.yaml 自动合并 +310 行），`git pull --rebase` 快进后双向 `0  0`，工作区仅 `config.yaml` 未跟踪（未跟踪不影响）；skip-list 无 `manual` 项，`issues-domain.md` 0 项，三处一致。
- 提取量：候选 9 个（`match Match` 1 / `oc-cn-domain` 8）；主域归并后 6 个；公网裸 IP 0；skip-list 命中 0；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定（6 主域）：covered 4 / uncovered 2（brand-anchor 0）。
- 补录明细（2 条规则，2 文件）：
  - **`direct.yaml`（+1，payload 595 → 596）**：既有组「东方财富 / 东方财富证券（2026-10-23 漏网之鱼补录）」追加 `DOMAIN-SUFFIX,dftzj.com`——`a1.dftzj.com` ×2 + `a2.dftzj.com` ×2 + `emcharts.dftzj.com` ×10（均 firefox，`oc-cn-domain`）。依据 **判据 5 品牌字面+厂商语义实证**：RDAP（`rdap.verisign.com/com/v1`）注册商 Alibaba Cloud Computing (Beijing) Co., Ltd.（handle 420）+ NS `VIP3/VIP4.ALIDNS.COM`（国内解析）；首页 `https://dftzj.com` 200，页面文案实证「东方财富网 / 天天基金网 / 运维平台」；DoH 显示 `emcharts` 子域 CNAME → `eo.dnse1.com`（腾讯 EdgeOne）+ `queniukt.com`（七牛）——国内 CDN、国内服务归 `direct.yaml`，并入文件内既有东方财富分组而非新建。
  - **`proxy.yaml`（+1，payload 1191 → 1192）**：新组「海外站点 / 服务（2026-12-14 漏网之鱼补录）」追加 `DOMAIN-SUFFIX,composio.dev`——`logos.composio.dev` ×12（`Hermes Helper`，`match Match`）。依据：Composio 为海外 AI Agent 工具集成平台（官网 200 title「Composio」）；RDAP（`pubapi.registry.google`）注册商 GoDaddy.com, LLC + NS `serenity/simon.ns.cloudflare.com`；DoH 显示 `logos` 子域 CNAME → `vercel-dns-013.com`（Vercel 托管）；无国内实证 → 依 2026-10-28 用户裁定「无国内实证的海外公司杂项统一归 `proxy.yaml`」，不新建厂商文件。
- 未收录及原因：无。无主端点 0、广告/追踪 0、伪域名/探针 0、公网裸 IP 0。
- 整批跳过：covered 4 主域，全部为微信系 `oc-cn-domain` 命中——`qlogo.cn`（`wx.qlogo.cn` ×88）、`qpic.cn`（`mmbiz.qpic.cn` ×16、`wework.qpic.cn` ×4）、`servicewechat.com`（主域 ×2）、`weixin.com`（`shortcloud.weixin.com` ×2），分别见 `wechat.yaml:10` / `:11` / `:6` / `:4`；进程 `WeChat` / `WeChatAppEx Helper`，规则集先于本地 yaml 匹配属预期现象。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` / `skip` 新增均 0，本轮无新裁决项，AGENTS.md 清单无需同步）。
- 自检结果：`find_duplicates.py` 扫描 20 文件，文件内重复 0；跨文件重复 1 条 `DOMAIN-SUFFIX,ibkr.com.cn`（`direct.yaml:923` + `ibkr.yaml:7`）——**非本轮引入**，系 2026-12-03 `.cn` 域名并入 `direct.yaml` 的迁移遗留基线（12-09 起连续记录），按 skill 第 9 节保留待交互式会话定案；`yaml.safe_load` 校验 `direct.yaml`（payload 596）/ `proxy.yaml`（payload 1192）通过；`check_coverage` 复跑确认 `dftzj.com` / `composio.dev` 均已 COVERED（covered 2 / uncovered 0）。
- Git：main 提交（`direct.yaml` + `proxy.yaml` + `scripts/find-duplicates/duplicates.json` + `changelog.md` + `.agents/memory/2026-12-14.md`；`DUPLICATES.md` 内容未变故未入库）→ push → 校验 `0  0`。

## 2026-12-13 漏网之鱼归类：12-12 日志 1 条规则补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-12-12_08-05-11`（`clashx.log` / `clashx_core_12_08-05-23.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，`cp -R` 自 `~/.config/clash.meta/logs` 只读复制，未 mv/rm 源目录；源目录 12-12 前缀仅此一个文件夹，仓库 `log/clashx-meta-log/` 侧此前为空，cp 前确认无同名目标、无套娃）。`diff -rq` 确认仓库副本与源目录 4 文件完全一致。同步准备：首次 `git fetch` 报 `LibreSSL SSL_connect: SSL_ERROR_SYSCALL`，按 skill 第 15 节诊断——同刻 7893 端口 `nc -z` 通、`rdap.org` / `cloudflare-dns.com` 走同一代理均 000（节点级问题），Clash API 查 `Github` 组当前节点「日本_自动回退」测速 Timeout，改测「香港自动」370ms，临时切换到「香港自动」（`PUT /proxies/Github` 返回 204）后 `git fetch`/`git pull --rebase` 立即恢复，本轮全部 git 操作完成后已切回原节点「日本_自动回退」；`git pull --rebase` 快进 bot 提交 `9665550`（reject.yaml 自动合并 +394 行）后双向 `0  0`，工作区仅 `config.yaml` 未跟踪（未跟踪不影响）；skip-list 无 `manual` 项，`issues-domain.md` 0 项，三处一致。
- 提取量：候选 13 个（`match Match` 3 / `oc-cn-domain` 10）；主域归并后 8 个；公网裸 IP 0；skip-list 命中 0；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定（8 主域）：covered 7 / uncovered 1（brand-anchor 0）。
- 补录明细（1 条规则，1 文件）：
  - **`proxy.yaml`（+1，payload 1190 → 1191）**：新组「海外站点 / 服务（2026-12-13 漏网之鱼补录）」追加 `DOMAIN-SUFFIX,canva.com`——`www.canva.com` ×1 + `static.canva.com` ×1（均 firefox，`match Match`）。依据：Canva 为在线设计 SaaS（澳洲 Canva Pty Ltd 海外服务，库内无 `canva.yaml` 亦无任何业务文件收录），RDAP（`rdap.verisign.com/com/v1`）实证注册 2001-05-05 / 注册商 Gandi（handle 81）/ NS 四段 AWSDNS（`NS-1421.AWSDNS-49.ORG` 等，AWS 托管，无国内 NS 痕迹），无国内实证 → 依 2026-10-28 用户裁定「无国内实证、无海外公司归属的域名统一归 `proxy.yaml`」兜底，不新建厂商文件。
- 未收录及原因：无。无主端点 0、广告/追踪 0、伪域名/探针 0、公网裸 IP 0。
- 整批跳过：covered 7 主域，全部为微信系 `oc-cn-domain` 命中——`qlogo.cn`（`wx.qlogo.cn` ×110，`WeChat` ×105 + `WeChatAppEx Helper` ×5）、`qpic.cn`（`mmbiz.qpic.cn` ×25、`mmecoa.qpic.cn` ×12、`wxpay.qpic.cn` ×1）、`weixin.com`（`shortcloud.weixin.com` ×8）、`servicewechat.com`（主域 ×2 + `res.` / `sh.` 各 ×1）、`wechat.com`（`mmhead.hk.wechat.com` ×2）、`weixinbridge.com`（`cube.weixinbridge.com` ×1），分别见 `wechat.yaml:10` / `:11` / `:4` / `:6` / `:5` / `:12`；`githubusercontent.com`（`gist.githubusercontent.com` ×1，无进程）见 `github.yaml:4`。规则集先于本地 yaml 匹配属预期现象。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` / `skip` 新增均 0，本轮无新裁决项，AGENTS.md 清单无需同步）。
- 自检结果：`find_duplicates.py` 扫描 20 文件，文件内重复 0；跨文件重复 1 条 `DOMAIN-SUFFIX,ibkr.com.cn`（`direct.yaml` + `ibkr.yaml`）——**非本轮引入**，系 2026-12-03 `.cn` 域名并入 `direct.yaml` 时误伤 `ibkr.yaml` 拆出内容的遗留基线（12-09 / 12-11 / 12-12 轮已连续记录，`git log -- ibkr.yaml direct.yaml` 定位至 `0548720` 之后的迁移提交），按 skill 第 9 节保留待交互式会话核对运行配置后定案；`yaml.safe_load` 校验 `proxy.yaml`（payload 1191）通过；`check_coverage` 复跑确认 `canva.com` 已 COVERED（`proxy.yaml:1547`）。
- Git：main 提交（`proxy.yaml` + `scripts/find-duplicates/duplicates.json` + `changelog.md` + `.agents/memory/2026-12-13.md`；`DUPLICATES.md` 内容未变故未入库）→ push → 校验 `0  0`。

## 2026-12-12 漏网之鱼归类：12-11 日志 1 条规则补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-12-11_09-29-08`（`clashx.log` / `clashx_core_11_09-29-23.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，`cp -R` 自 `~/.config/clash.meta/logs` 只读复制，未 mv/rm 源目录；源目录 12-11 前缀仅此一个文件夹，仓库 `log/clashx-meta-log/` 侧此前为空，cp 前确认无同名目标无套娃）。`diff -rq` 确认仓库副本与源目录 4 文件完全一致。同步准备：`git fetch` 发现 bot 提交 `f29e91a`（reject.yaml 自动合并 +379 行），`git pull --rebase` 快进后双向 `0  0`，工作区仅 `config.yaml` 未跟踪（未跟踪不影响）；skip-list 无 `manual` 项，`issues-domain.md` 0 项，三处一致。
- 提取量：候选 6 个（`match Match` 1 / `oc-cn-domain` 5）；主域归并后 5 个；公网裸 IP 0；skip-list 命中 0；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定（5 主域）：covered 4 / uncovered 1（brand-anchor 1）。
- 补录明细（1 条规则，1 文件）：
  - **`proxy.yaml`（+1，payload 1189 → 1190）**：新组「海外站点 / 服务（2026-12-12 漏网之鱼补录）」追加 `DOMAIN-SUFFIX,tampermonkey.net`——`www.tampermonkey.net` ×1（firefox）。依据 **判据 2 同厂商兄弟域 + 文件内既有落盘**：`proxy.yaml:1042` 已有同厂商 `DOMAIN,blacklist.tampermonkey.net`（2026-09-29 补录，位于「网站功能组件」组），`check_coverage` 亦返回 BRAND-ANCHOR 指向该行；Tampermonkey 为浏览器用户脚本管理器官方站，海外需代理归 `proxy.yaml`。原精确主机规则保留（精确优先于 suffix，行为不变）。
- 未收录及原因：无。无主端点 0、广告/追踪 0、伪域名/探针 0。
- 整批跳过：covered 4 主域，全部为微信系 `oc-cn-domain` 命中——`qlogo.cn`（`wx.qlogo.cn` ×78）/ `qpic.cn`（`mmbiz.qpic.cn` ×34、`mmecoa.qpic.cn` ×1）/ `weixinbridge.com`（`cube.weixinbridge.com` ×20）/ `servicewechat.com`（×1），分别见 `wechat.yaml:10` / `:11` / `:12` / `:6`；进程 `WeChat` / `WeChatAppEx Helper`，规则集先于本地 yaml 匹配属预期现象。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` / `skip` 新增均 0，本轮无新裁决项，AGENTS.md 清单无需同步）。
- 自检结果：`find_duplicates.py` 扫描 20 文件，文件内重复 0；跨文件重复 1 条 `DOMAIN-SUFFIX,ibkr.com.cn`（`direct.yaml:923` + `ibkr.yaml:7`）——**非本轮引入**，`git log -S` 定位系 `fe60583`「全部 .cn 域名规则并入 direct.yaml」批量迁移误伤（`ibkr.yaml` 2026-12-03 拆出时已含该条），与 12-11 轮记录同源；因运行配置副本 `config.yaml` 已过期（无 `RULE-SET,ibkr` 引用），无法本地确认 `ibkr.yaml` 是否在运行配置中被引用，删除任一侧都可能改变实际匹配，故按 skill 第 9 节「历史重复不在本次处理范围」保留，留待交互式会话核对运行配置后定案；`yaml.safe_load` 校验 `proxy.yaml`（payload 1190）通过；`check_coverage` 复跑确认 `tampermonkey.net` 已 COVERED。
- Git：main 提交 `7a185a1`（4 文件：`proxy.yaml` + `scripts/find-duplicates/duplicates.json` + `changelog.md` + `.agents/memory/2026-12-12.md`；`DUPLICATES.md` 内容未变故未入库）→ push（`f29e91a..7a185a1`）→ 校验 `0  0`。

## 2026-12-11 漏网之鱼归类：12-10 日志 2 条规则补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-12-10_10-23-28`（`clashx.log` / `clashx_core_10_10-23-39.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，`cp -R` 自 `~/.config/clash.meta/logs` 只读复制，未 mv/rm 源目录；源目录 12-10 前缀仅此一个文件夹，仓库 `log/clashx-meta-log/` 侧此前为空）。`diff -rq` 确认仓库副本与源目录 4 文件完全一致。同步准备：`git fetch` 发现 bot 提交 `5e0b271`（reject.yaml 自动合并 +388 行），`git pull --rebase` 快进后双向 `0  0`，工作区仅 `config.yaml` 未跟踪；代理 7893 `nc -z` 通；skip-list 无 `manual` 项，`issues-domain.md` 0 项，三处一致。
- 提取量：候选 11 个（`match Match` 2 / `oc-cn-domain` 9）；主域归并后 8 个；公网裸 IP 1；skip-list 命中 0；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定（8 主域 + 1 IP）：covered 7 / uncovered 2（brand-anchor 0）。
- 补录明细（2 条规则，2 文件）：
  - **`proxy.yaml`（+1，payload 1188 → 1189）**：「工具 / 软件 / 开发」既有组 `DOMAIN-SUFFIX,xda-developers.com` 之后追加 `DOMAIN-SUFFIX,xdaforums.com`——`xdaforums.com` ×1（firefox，10:25:53，`漏网之鱼[🇺🇸美国洛杉矶2S2]`）。依据 **判据 2 同厂商兄弟域 + 文件内既有成组约定**：`xdaforums.com` 是 XDA Developers 官方论坛域，与同组已有 `xda-developers.com` 属同一厂商成对域；海外站点需代理归 `proxy.yaml`。
  - **`apple.yaml`（+1，payload 102 → 103）**：「Apple IP 段」既有组追加 `IP-CIDR,17.188.171.33/32,no-resolve`——`17.188.171.33` ×2（无进程，23:14 及同会话 `--> :443 match Match`）。依据 **判据 7 裸 IP 判据 = 同厂商 IP 分组已存在**：RDAP ARIN 查询返回 `NET-17-0-0-0-1` / `APPLE-WWNET`（entities `APPLEC-1-Z`、`APPLE141-ARIN`），确认属 17/8 苹果自有网段（该网段起点 `17.0.0.0` 即库内既有句柄），`apple.yaml` 已有「Apple IP 段」组，零歧义补录；`check_coverage` 复跑显示该句柄对应真实地址 `17.188.171.33`，此前 UNCOVERED。
- 未收录及原因：无。无主端点 0、广告/追踪 0。
- 整批跳过：covered 7 主域——微信系 `qlogo.cn`（`wx.qlogo.cn` ×76）/ `qpic.cn`（`mmbiz` ×42、`mpvideo` ×2、`mmecoa` ×1）/ `weixinbridge.com`（`cube.` ×20）/ `weixin.com`（`shortcloud.` ×4）/ `servicewechat.com`（×2）均见 `wechat.yaml`，`oc-cn-domain` 命中为规则集先于本地 yaml 匹配的预期现象；`duifene.com`（`fs.duifene.com` ×6，firefox）见 `direct.yaml:553`；`agentclientprotocol.com` 见 `proxy.yaml:1534`（12-10 自动化轮补录）。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` / `skip` 新增均 0，本轮无新裁决项，AGENTS.md 清单无需同步）。
- 自检结果：`find_duplicates.py` 扫描 20 文件，文件内重复 0；跨文件重复 1 条 `DOMAIN-SUFFIX,ibkr.com.cn`（`direct.yaml` + `ibkr.yaml`）——非本轮引入，系 2026-12-03 `.cn` 迁移遗留基线；`yaml.safe_load` 校验 `apple.yaml`（payload 103）/ `proxy.yaml`（payload 1189）均通过；`check_coverage` 复跑确认 `xdaforums.com` 与 `17.188.171.33` 均 COVERED。
- Git：main 提交（`apple.yaml` + `proxy.yaml` + `scripts/find-duplicates/DUPLICATES.md` + `scripts/find-duplicates/duplicates.json` + `changelog.md` + `.agents/memory/2026-12-11.md`）→ push → 校验 `0  0`。

## 2026-12-10 漏网之鱼归类：12-09 日志增量 1 条规则补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-12-09_08-18-16`（`clashx.log` / `clashx_core_09_08-18-38.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，`cp -R` 自 `~/.config/clash.meta/logs` 只读复制，未 mv/rm 源目录）。该文件夹 2026-12-09 已按用户指定做过一次**当天快照**处理（快照截止 18:25，副本已归档至 `log/archive/2026-12-09_08-18-16`）；本轮源目录文件已追加至 23:59，`diff -rq` 对比归档快照确认 `clashx.log` / `clashx_core_09_08-18-38.log` / `clashx_mihomo.log` 三个文件均有增长，故按 AGENTS.md「changelog 有记录 ≠ 已处理完」纪律处理增量。同步准备：首次 `git fetch` 报 `LibreSSL SSL_connect: SSL_ERROR_SYSCALL`，同刻 `curl https://github.com` 走 7893 返回 200（节点「日本_自动回退」正常），重试即成功，未切组；`git pull --rebase` 快进 bot 提交 `ae32fb4`（reject.yaml +397 行）后双向 `0  0`，工作区仅 `config.yaml` 未跟踪；skip-list 无 `manual` 项，`issues-domain.md` 0 项，三处一致。
- 提取量（全量口径）：候选 23 个（`match Match` 10 / `oc-cn-domain` 13）；主域归并后 18 个；公网裸 IP 0；skip-list 命中 0；manual 命中 0；伪域名 0、探针 0、私有 IP 0。**与 12-09 快照的差集**：新增 4 条域名行——`cdn.agentclientprotocol.com`（14 次）、`mmhead.c2c.wechat.com`（4 次）、`shortcloud.weixin.com`（2 次）、`axiom.co`（精确主机 1 次）；后三者主域已覆盖，实际待判仅 1 个。
- `check_coverage` 判定（18 主域）：covered 17 / uncovered 1（brand-anchor 0）；增量项中 `wechat.com` @ `wechat.yaml:5`、`weixin.com` @ `wechat.yaml:4` 已覆盖。
- 补录明细（1 条规则，1 文件）：
  - **`proxy.yaml`（+1，payload 1187 → 1188）**：「AI 编程工具 / Agent 工作台（2026-12-09 漏网之鱼补录）」既有组追加 `DOMAIN-SUFFIX,agentclientprotocol.com`——`cdn.agentclientprotocol.com` ×14，进程 `T3 Code (Nightly)` / `T3 Code (Nightly) Helper`，18:50 同会话，与本组既有 `t3.codes` / `axiom.co` 同批；DoH NS `beau/vera.ns.cloudflare.com`，首页 200 title「Introduction - Agent Client Protocol」，即 ACP（Agent Client Protocol）官方站/CDN，T3 Code 为其客户端。依据 **判据 2 同文件既有成组约定**（同组 `t3.codes` 即 T3 Code）+ 进程名实证，海外需代理归 `proxy.yaml`。
- 未收录及原因：无。公网裸 IP 0。
- 整批跳过：covered 17 主域——微信系 `qlogo.cn` / `qpic.cn` / `weixinbridge.com` / `wechat.com` / `weixin.com` / `servicewechat.com`（`wechat.yaml`，`oc-cn-domain` 命中为规则集先于本地 yaml 匹配的预期现象）；`herdr.dev` / `clash.md` / `t3.codes` / `axiom.co` / `price-target.com`（`proxy.yaml`，2026-12-09 两轮补录）；`grn.cn` / `grnvip.cn` / `citynewsservice.cn` / `300hu.com` / `shine.cn` / `zimgs.cn`（`direct.yaml`，此前轮次补录）。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` / `skip` 新增均 0，本轮无新裁决项，AGENTS.md 清单无需同步）。
- 自检结果：`find_duplicates.py` 扫描 20 文件，文件内重复 0；跨文件重复 1 条 `DOMAIN-SUFFIX,ibkr.com.cn`（`direct.yaml` + `ibkr.yaml`）——非本轮引入，系 2026-12-03 `.cn` 迁移遗留基线；`yaml.safe_load` 校验 `proxy.yaml`（payload 1188）通过；`check_coverage` 复跑确认 `agentclientprotocol.com` 已 COVERED。
- Git：main 提交（`proxy.yaml` + `duplicates.json` + `changelog.md`）→ push → 校验 `0  0`。

## 2026-12-09 漏网之鱼归类：12-09 日志 6 条规则补录（用户指定处理当天最新日志）

- 数据来源：`log/clashx-meta-log/2026-12-09_08-18-16`（`clashx.log` / `clashx_core_09_08-18-38.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，`cp -R` 自 `~/.config/clash.meta/logs` 只读复制，未 mv/rm 源目录；源目录 12-09 前缀仅此一个文件夹，仓库侧此前为空）。`diff -rq` 确认副本与源目录一致。**本轮为用户显式指定处理当天最新日志**（非常规「只处理昨天」节奏），日志仍在实时写入，快照截至复制时刻 18:25；18:25 之后的流量不在本轮范围内。同步准备：`git fetch` 后与远程双向 `0  0`，工作区仅 `config.yaml` 未跟踪；skip-list 无 `manual` 项，`issues-domain.md` 0 项，三处一致。
- 提取量：候选 19 个（`match Match` 8 / `oc-cn-domain` 11）；主域归并后 15 个；公网裸 IP 0；skip-list 命中 0；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定：covered 9 / uncovered 6（brand-anchor 0）。
- 补录明细（6 条规则，2 文件）：
  - **`proxy.yaml`（+4，payload 1183 → 1187）**：
    - 「代理 / VPN / 隐私工具」既有组追加 `clash.md`（firefox ×16，16:00-16:15）——首页 200 title「Clash for Apple Platforms」，正文实证为 ProjectClash 的 mihomo 内核 Apple 平台客户端官网（`github.com/ProjectClash/Clash`），属代理工具官网。
    - 新组「AI 编程工具 / Agent 工作台（2026-12-09 漏网之鱼补录）」3 条：
      - `herdr.dev`（54 次：主域 52 为 curl / 2 为 firefox，另有 `assets.` ×4 / `releases.` ×2）——本机 `~/.local/bin/herdr` v0.9.5 实证为 Herdr 终端工作区管理器（官网 title「Herdr: no two look alike」，二进制内 `https://herdr.dev/latest.json` / `preview.json`），判据 2 同厂商兄弟域；
      - `t3.codes`（主域 ×2 firefox + `clerk.t3.codes` ×6）——进程 `T3 Code (Nightly)` / `T3 Code (Nightly) Helper`，官网 title「T3 Code | The open-source control plane for coding agents」；`ingest.t3.codes` 已由 reject 上游规则拦截（日志 `match RuleSet(reject) using REJECT`），reject 为 rules 首条，本组规则不影响其 REJECT 结果；
      - `axiom.co`（`us-east-1.aws.edge.axiom.co` ×4）——进程 `T3 Code (Nightly)`，官网 title「Axiom - The modern machine data platform」，为 T3 Code 遥测边缘。
  - **`direct.yaml`（+2，payload 593 → 595）**：
    - 新组「贵人鸟 / GRN（2026-12-09 漏网之鱼补录）」：`grn.cn`（`www.grn.cn` ×12，oc-cn-domain，DoH NS `ns1/ns2.cnolnic.com`，首页 200 title「贵人鸟」）与 `grnvip.cn`（`sale.grnvip.cn/suger/` ×4，同会话 16:46-16:48，DoH NS `ns3/ns4.myhostadmin.net`，SUGER 订货/账套系统登录页）——判据 2 同厂商兄弟域（`grn` + 贵人鸟 VIP）；`.cn` 按用户裁定归 `direct.yaml`。
- 未收录及原因：无。公网裸 IP 0。
- 整批跳过：covered 9 主域——微信系 `qlogo.cn` / `qpic.cn` / `weixinbridge.com` / `servicewechat.com`（`wechat.yaml`，`oc-cn-domain` 命中为规则集先于本地 yaml 匹配的预期现象）；`citynewsservice.cn` / `300hu.com` / `shine.cn` / `zimgs.cn`（`direct.yaml`，均 2026-12-09 自动化轮补录）；`price-target.com`（`proxy.yaml`，同日自动化轮补录）。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` / `skip` 新增均 0，本轮无新裁决项，AGENTS.md 清单无需同步）。
- 自检结果：`find_duplicates.py` 扫描 20 文件，文件内重复 0；跨文件重复 1 条 `DOMAIN-SUFFIX,ibkr.com.cn`（`direct.yaml` + `ibkr.yaml`）——非本轮引入，系 2026-12-03 `.cn` 迁移遗留；`yaml.safe_load` 校验 `proxy.yaml`（payload 1187）/ `direct.yaml`（payload 595）均通过；`check_coverage` 复跑确认本轮 6 个补录目标全部 COVERED。
- Git：main 提交（`proxy.yaml` + `direct.yaml` + `changelog.md` + `duplicates.json`）→ push → 校验 `0  0`。

## 2026-12-09 漏网之鱼归类：12-08 日志 9 条规则补录（京东系 4 条 + 上海日报平台站 2 条，自动化轮）

- 数据来源：`log/clashx-meta-log/2026-12-08_08-18-12`（`clashx.log` / `clashx_core_08_08-18-28.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，`cp -R` 自 `~/.config/clash.meta/logs` 只读复制，未 mv/rm 源目录；源目录仅此一个 12-08 前缀文件夹，仓库 `log/clashx-meta-log/` 侧此前为空）。`diff -rq` 确认仓库副本与源目录 4 文件完全一致。同步准备：`git fetch` 发现远程 bot 提交 `a777922`（reject.yaml 自动合并 +2039 行）；首次 `git pull --rebase` 因 GitHub 节点不可用失败（`LibreSSL SSL_connect: SSL_ERROR_SYSCALL`，同刻 `google.com` / `cdn.jsdelivr.net` 走 7893 均 200，判定为 `Github` 策略组所选节点「日本_自动回退」超时），按第 15 节切至「🇺🇸美国自动」（delay 547ms）后快进成功，双向 `0  0`，工作区仅 `config.yaml` 未跟踪。
- 提取量：候选 62 个（`match Match` 13 / `oc-cn-domain` 49）；主域归并后 33 个；公网裸 IP 0；skip-list 命中 1（`adhuanxiao.com` 广告 SDK，整批不落盘）；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定：covered 21 / uncovered 11（brand-anchor 7：`digicert.com`、`workers.dev` 及若干已覆盖项附带锚点）。`workers.dev` 为 Cloudflare 公共后缀（PSL）误报，3 个命中子域（`*.he-ximao.workers.dev` / `tail.developers.workers.dev` / `universal-nav-registry-production.cfapi.workers.dev`）均已有精确规则，整批跳过、不加主域规则。
- 补录明细（9 条规则，2 文件）：
  - **`direct.yaml`（+7，payload 586 → 593）**：
    - 新组「京东（2026-12-09 漏网之鱼补录）」4 条：`360buyimg.com`（`storage.` 21 / `m.` 3 / `m8.` 3 / `storage23.` 3 / `cdnpay.` / `apk.` / `m15.` / `nakedeye.` / `storage11.` 共 32 次，DoH NS `ns1-5.jdcache.com` 即京东自有 DNS）；`jdpay.com`（`aks.jdpay.com` 京东支付风控 SDK ×1，同 `jdcache.com` NS）；`300hu.com`（`vod.300hu.com` ×1，DoH NS `ns1-5.jd.com` 强证据）；`jddebug.com`（4 个 32 位 hex 子域共 5 次，主域 NXDOMAIN、RDAP 注册商 Xin Net + 自建 NS `ns1/ns2.jddebug.com`、注册 2017，与同批京东流量 19:56-19:58 同会话）。依据 **判据 5 品牌字面在域内 + 该厂商已落盘**（`jd.com` @ direct.yaml:353），且 4 域同批京东 App 会话互证；按 2026-10-28 用户裁定国内厂商杂项归 `direct.yaml`。
    - 「国内新闻 / 财经媒体」既有组追加 `shine.cn`（`www.shine.cn` ×2）与 `citynewsservice.cn`（`www.` ×1）——同社同站点（HTTP 直连 200 title「City News Service: Shanghai's OFFICIAL Beacon of Urban Life, News」），DoH NS 均 `dns31/dns32.hichina.com`，与同组 `shanghaidaily.com`（上海日报）同厂牌（**判据 2 同厂商兄弟域**）；`.cn` 按用户裁定归直连。
    - 「国内 CDN / 图片」既有组追加 `zimgs.cn`（`s2.zimgs.cn` ×1，NS `ns3-5.aliyun.com`，根路径 404，zimg 自建图床；`.cn` 归直连）。
  - **`proxy.yaml`（+2，payload 1181 → 1183）**：
    - 「宾夕法尼亚州立大学」组（OCSP 证书组）追加 `DOMAIN,ocsp2.digicert.com`（trustd ×3，CNAME `ocsp.edge.digicert.com` → `cdp1.digicert.com.akamaized.net`）——**判据 3「品牌 + 固定后缀」成对先例**，同组已有 `ocsp.digicert.com`，精确主机收录（判据 8）。
    - 新组「海外站点 / 服务（2026-12-09 漏网之鱼补录）」`price-target.com`（×2，进程 `Google Chrome for Testing Helper (Aperitif)`）：RDAP 注册商 GoDaddy + Cloudflare NS（`coco/john.ns.cloudflare.com`），首页 403「Just a moment...」CF 挑战，无品牌指向、无国内实证 → 依 2026-10-28 用户裁定「无国内实证、无海外公司归属 → proxy.yaml」兜底。
- 未收录及原因：无。公网裸 IP 0。
- 整批跳过：covered 21 主域（微信系 `qlogo.cn` / `qpic.cn` / `wechatpay.cn` / `weixin.com` / `weixinbridge.com` / `servicewechat.com` / `wechat.com`——`oc-cn-domain` 命中为规则集先于本地 yaml 匹配的预期现象；`aihot.news` / `guozhivip.com` / `ndcpp.com` / `news.cn` / `tmtpost.com` / `alipay.cn` / `cloudflarepreviews.com` / `cls.cn` / `ifeng.com` / `shanghaidaily.com` / `weibo.com` / `xinhuanet.com` / `cmbimg.cn` / `xinmin.cn` 均已于此前轮次补录）；`digicert.com` 主域本身不收录（已有 `ocsp.` / `cacerts.` / `vmc.` 精确规则，判据 8）；`workers.dev` PSL 误报整批跳过。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` 新增 0）。skip-list `skip` 新增 1 项：`roiplusad.com`（`adx.roiplusad.com` ADX 广告交易平台，19:55-19:56 共 9 次，广告/追踪类整批不落盘）。
- 自检结果：`find_duplicates.py` 扫描 20 文件，文件内重复 0；跨文件重复 1 条 `DOMAIN-SUFFIX,ibkr.com.cn`（`direct.yaml` + `ibkr.yaml`）——**非本轮引入**，系 2026-12-03 `.cn` 迁移遗留；`yaml.safe_load` 校验 `direct.yaml`（payload 593）/ `proxy.yaml`（payload 1183）均通过；`check_coverage` 复跑确认本轮 9 个新补录目标全部 COVERED（`roiplusad.com` 仍 UNCOVERED，符合广告类不落盘预期）。
- Git：main 提交（`direct.yaml` + `proxy.yaml` + `skip-list.txt` + `duplicates.json` + `changelog.md`）→ push → 校验 `0  0`。收尾将 `Github` 策略组切回原节点「日本_自动回退」。

## 2026-12-08 漏网之鱼归类：12-07 日志 19 条规则补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-12-07_09-09-24`（`clashx.log` / `clashx_core_07_09-09-37.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，`cp -R` 自 `~/.config/clash.meta/logs` 只读复制，未 mv/rm 源目录；源目录仅此一个 12-07 前缀文件夹，仓库 `log/clashx-meta-log/` 侧此前为空）。`diff -rq` 确认仓库副本与源目录 4 文件完全一致。同步准备：`git fetch` 发现远程新增 bot 提交 `98c855b`（reject.yaml 自动合并 +714 行），`git pull --rebase` 快进后与远程双向 `0  0`，工作区仅 `config.yaml` 未跟踪。
- 提取量：候选 62 个（`match Match` 8 / `oc-cn-domain` 54）；主域归并后 29 个；公网裸 IP 4 个（`1.1.1.1` @ proxy.yaml:161 / `1.0.0.1` @ proxy.yaml:160 / `8.8.8.8` @ google.yaml:14 / `8.8.4.4` @ google.yaml:15，全部 COVERED）；skip-list 命中 0；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定：covered 11 / uncovered 18（brand-anchor 2：`alipay.cn` → `alipay.com` @ direct.yaml:782；`workers.dev` → `rapid-disk-29c72222.he-ximao.workers.dev` @ proxy.yaml:306，后者为**误报**——`workers.dev` 是 Cloudflare 公共后缀（PSL），不可加主域规则，锚点实为同 owner 精确子域，按子域分别处理）。
- 补录明细（19 条规则，2 文件）：
  - **`direct.yaml`（+16，payload 570 → 586）**：
    - 「新浪 / Sina」既有组追加 `sinajs.cn`（`js.t.sinajs.cn` ×2）/ `weibo.com`（`passport.`+`s.`+主域 共 10 次，直连 200「Sina Visitor System」）/ `weibo.cn`（`v2.qr.weibo.cn` ×4）——依据 **判据 2 同厂商兄弟域**，DoH NS 全为 `ns*.sina.com.cn` / `ns*.sina.com`，同组已有 `sina.com.cn` / `sinaimg.cn`；微博归新浪系与 2026-11-28 该组建立口径一致（历史 changelog 已记「新浪系全库未覆盖，宜归新浪系」）。
    - 「支付宝 / 蚂蚁集团」既有组追加 `alipay.cn`（`u.alipay.cn` ×1，直连 200 title「支付宝」）——**判据 1 BRAND-ANCHOR**（`check_coverage` 自动输出 `alipay.com` @ direct.yaml:782），DoH NS `ns1-4.alipay.com` 强证据。
    - 「网易门户 / CDN」既有组追加 `126.net`（`cstaticdun.126.net` ×2，网易易盾验证码静态资源）——**判据 2**，同组已有 `127.net`，DoH NS `ns1-8.nease.net` / `166.com`。
    - 「国内 CDN / 图片」既有组追加 `cmbimg.cn`（`mbmodulecdn.cmbimg.cn` ×1，子域直连 200）——DoH NS `ns1-4.cmbchina.cn` 即招行自有 DNS，属招商银行图片 CDN；CDN 域按杂项归直连，不新建厂商文件。
    - 「国内 AI 平台」既有组追加 `aihot.news`（主域 ×5）——DoH NS `booth/sweater.dnspod.net`，直连 200 title「AI 新闻资讯：今日 AI 热点与大模型动态精选 · AIHOT」，国内 AI 资讯站。
    - 「国内门户 / 搜索 / 公共服务」既有组追加 `guozhivip.com`（主域 ×272，本轮最高频）——DoH NS `dns9/10.hichina.com`，CNAME `hyu7896680001.my3w.com`（阿里云万网虚拟主机），HTTP 直连 200 title「果汁导航 - 上网从这里开始！」。
    - 新组「国内新闻 / 财经媒体（2026-12-08 漏网之鱼补录）」8 条：`cls.cn`（财联社，6 子域共 66 次，NS vip3/vip4.alidns.com，200）/ `xinmin.cn`（新民网，4 子域 30 次，NS ns3/ns4.dnsv4.com，200）/ `news.cn`（新华网，7 子域 26 次，NS ns1.news.cn + cdns.cn，200）/ `xinhuanet.com`（`lib.` ×10，NS cdns.cn，判据 2 新华网同厂商兄弟域，200）/ `ifeng.com`（凤凰网，`err.ifengcloud.`+`feng.` 11 次，NS ns3/ns4.dnsv5.com，200）/ `ifengimg.com`（凤凰网图片 CDN，4 子域 11 次，同 NS 同厂商判据 2）/ `tmtpost.com`（钛媒体，`www.` ×2，NS alidns，200）/ `shanghaidaily.com`（上海日报 City News Service，`www.` ×6，NS dns3/4.hichina.com，HTTP 直连 200）。
  - **`proxy.yaml`（+3，payload 1178 → 1181）**：
    - 「CF」既有组追加 `cloudflarepreviews.com`（`UUID.preview`+`rawhttp` 共 4 次）与 `developers.workers.dev`（`tail.developers.workers.dev` ×4）——**判据 2 同厂商兄弟域**，CF 组已有 `cloudflare.com` / `.dev` / `.net` / `cloudflaremirrors.com`；DoH NS `jobs/meera.ns.cloudflare.com`；22:42 那批与 `e00e2ad9.quick-edit-workers.devprod.cloudflare.dev`（已 COVERED @ proxy.yaml:151 `cloudflare.dev`）/ `he-ximao.workers.dev` 同批出现，实证为 Cloudflare 控制台 Workers/Pages 编辑器与 Tail 日志调试流量。
    - 「自建」既有组：原精确规则 `DOMAIN-SUFFIX,rapid-disk-29c72222.he-ximao.workers.dev` **扩为 `DOMAIN-SUFFIX,he-ximao.workers.dev`**——依据 **判据 2 同 owner 兄弟域**（`he-ximao` 即用户 heximao 的 workers.dev account），覆盖本轮新增的 `0483a108dd3a4731838a354acf4192c5.he-ximao.workers.dev` ×2（CF 1042 未路由）；同组另有 `laower.wasmer.app`。规则数净 0（1 换 1）。
    - 新组「海外站点 / 服务（2026-12-08 漏网之鱼补录）」`universal-nav-registry-production.cfapi.workers.dev`（主域 ×8，firefox，11:15 / 22:36 / 22:42 三批）——根路径 404 `{"error":"not found"}`，workers.dev 上的具体 Worker（`cfapi` account），无品牌指向、无国内实证；按 2026-10-28 用户裁定「无国内实证、无海外公司归属 → proxy.yaml」兜底，因 `workers.dev` 为公共后缀只收精确子域。
- 未收录及原因：无。公网裸 IP 4 个全部 COVERED（`1.1.1.1` / `1.0.0.1` / `8.8.8.8` / `8.8.4.4`），无需补录。
- 整批跳过：covered 11 主域（`qlogo.cn` / `qpic.cn` / `weixin.com` / `wechatpay.cn` / `weixinbridge.com` / `wechat.com` / `servicewechat.com`——微信系 `oc-cn-domain` 命中属规则集先于本地 yaml 匹配的预期现象；`goofish.com` / `smjcdh.top` / `ndcpp.com` / `southcn.com` 均于此前轮次补录）。skip-list 命中 0、manual 命中 0。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` / `skip` 新增均 0，本轮无新裁决项，AGENTS.md 清单无需同步）。
- 自检结果：`find_duplicates.py` 扫描 20 文件，文件内重复 0；跨文件重复 1 条 `DOMAIN-SUFFIX,ibkr.com.cn`（`direct.yaml` + `ibkr.yaml`）——**非本轮引入**，系 2026-12-03 `.cn` 迁移与提交 `7262538` 叠加的既有历史重复，本轮不动；`yaml.safe_load` 校验 `direct.yaml`（payload 586）/ `proxy.yaml`（payload 1181）均通过；`check_coverage` 复跑确认本轮 18 个 UNCOVERED 主域与 4 个 workers.dev 子域全部转为 COVERED（仅 `workers.dev` 主域本身仍 UNCOVERED，符合不扩公共后缀的预期）。
- Git：main 提交（`direct.yaml` + `proxy.yaml` + `changelog.md` + `duplicates.json`）→ push → 校验 `0  0`。

## 2026-12-07 漏网之鱼归类：12-06 日志 1 条规则补录（pinduoduo.net，自动化轮）

- 数据来源：`log/clashx-meta-log/2026-12-06_05-44-08`（`clashx.log` / `clashx_core_06_05-44-22.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，`cp -R` 自 `~/.config/clash.meta/logs` 只读复制，未 mv/rm 源目录；源目录仅此一个 12-06 前缀文件夹，仓库 `log/clashx-meta-log/` 侧此前为空）。`diff -rq` 确认仓库副本与源目录 4 个文件一致、无缺漏。同步准备：`git fetch` 时发现远程新增 bot 提交 `279dc09`（reject.yaml 自动合并），`git pull --rebase` 快进后与远程双向 `0  0`，工作区仅 `config.yaml` 未跟踪。
- 提取量：候选 7 个（`match Match` 1 / `oc-cn-domain` 6）；主域归并后 6 个；公网裸 IP 0；skip-list 命中 0；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定：covered 5 / uncovered 1（brand-anchor 1：`pinduoduo.net` → `pinduoduo.com`）。
- 补录明细（1 条规则，1 文件）：
  - **`direct.yaml`（+1，payload 569 → 570）**：「拼多多」既有组（2026-10-22 建立，含 `pinduoduo.com` / `pddpic.com`）追加 `pinduoduo.net`——依据 AGENTS.md **判据 1 同标签 TLD 变体**（`check_coverage` 自动输出 `BRAND-ANCHOR: pinduoduo.com @ direct.yaml:374`，标签 `pinduoduo` 逐字符相同）；旁证日志实证 `m.pinduoduo.net`(1) 为 oc-cn-domain 命中走 DIRECT，与同批 23:41 拼多多 App 会话中 26 条 `*.pinduoduo.com` 命中同厂商同场景；参照 2026-10-22 该组 `pddpic.com` 按同厂商成组补录先例（判据 2）。归属国内直连与 2026-10-22 用户裁定「拼多多系高度归属国内 → direct.yaml」一致。
- 未收录及原因：无。其余 5 主域全部 COVERED 整批跳过（`duolingo.cn` @ `proxy.yaml:835`、`goofish.com` @ `direct.yaml:766`、`qpic.cn` @ `wechat.yaml:11`、`weixin.com` @ `wechat.yaml:4`、`cloudfunctions.net` @ `google.yaml:38`）。
- 整批跳过：covered 5 主域（微信系 `qpic.cn` / `weixin.com`——`oc-cn-domain` 命中为规则集先于本地 yaml 匹配的预期现象；`duolingo.cn` / `goofish.com` / `cloudfunctions.net` 均已于 2026-12-06 轮补录）。skip-list 命中 0。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` / `skip` 新增均 0，本轮无新裁决项，AGENTS.md 清单无需同步）。
- 自检结果：`find_duplicates.py` 扫描 20 文件，文件内重复 0；跨文件重复 1 条 `DOMAIN-SUFFIX,ibkr.com.cn`（`direct.yaml` + `ibkr.yaml`）——**非本轮引入**，系 2026-12-03 `.cn` 迁移与提交 `7262538` 叠加的既有历史重复，本轮不动；`yaml.safe_load` 校验 `direct.yaml`（payload 570）通过。
- Git：main 提交（`direct.yaml` + `changelog.md` + `duplicates.json`；`DUPLICATES.md` 内容与上轮一致未变更、无需入库）→ push → 校验 `0  0`。

## 2026-12-06 漏网之鱼归类：12-05 日志 12 条规则补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-12-05_05-37-42`（`clashx.log` / `clashx_core_05_05-37-56.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，`cp -R` 自 `~/.config/clash.meta/logs` 只读复制，未 mv/rm 源目录；源目录仅此一个 12-05 前缀文件夹，仓库侧此前为空）。同步准备：`git fetch` + `git pull --rebase` 后与远程双向 `0  0`，工作区仅 `config.yaml` 未跟踪。
- 提取量：候选 70 个（`match Match` 12 / `oc-cn-domain` 58）；主域归并后 49 个；公网裸 IP 9 个（`1.1.1.1` / `8.8.8.8` / `8.8.4.4` / `1.0.0.1` 已被覆盖，另 5 个未覆盖见下）；skip-list 命中 14（`aswpsdkeu.com` ×1 + `this-url-does-not-exist-*.invalid` 探针 13）；manual 命中 0；伪域名 0、探针 0（探针已由 skip-list 消化）、私有 IP 0。
- `check_coverage` 判定：covered 35 / uncovered 13（brand-anchor 3：`duolingo.cn` → `duolingo.com`、`alipay.com.cn` → `alipay.com`、`tbcdn.cn` → `tbcdn.com`）。
- 补录明细（12 条规则，3 文件）：
  - **`direct.yaml`（+9，payload 560 → 569）**：
    - 「淘宝 / 天猫 / 阿里巴巴」追加 `goofish.com`（闲鱼：`acs.m.`(11) + `video.`(7) + `passport.`(3) 共 21 次；RDAP 注册商 Alibaba Cloud Computing (Beijing) + NS `ns1/ns2.alibabadns.com`，`www.goofish.com` 首页 title「闲鱼 - 闲不住？上闲鱼！」）；`ele.me`（饿了么：`tb.ele.me`(1)，DoH NS `ns1/ns2.alibabadns.com`）——判据 5 品牌归属 + RDAP/NS 实证，阿里系国内服务。
    - 「CDN / 云」追加 `alibabausercontent.com`（`dinamicx.`(2) + `zconfig.`(2)，DoH NS `ns4-7.taobao.com`，阿里用户内容配置 CDN，与同组 `alicdn.com` / `alibabachengdun.com` 同厂）。
    - 「CDN / 证书 / DNS」追加 `tbcdn.cn`（`orange.tbcdn.cn`(1)，判据 1 同标签 TLD 变体，与同组 `tbcdn.com` 同族）。
    - 「字节系 CDN / 配置」追加 `bytegecko.com`（`lf-normal-gr-sourcecdn.bytegecko.com`(2)，firefox；判据 4 `byte*` 命名族 + DoH NS `vip3/vip4.alidns.com` + RDAP Alibaba Cloud 注册，字节 Gecko 动态化框架资源 CDN）。
    - 「抖音 / 头条 CDN 与网页版」追加 `douyinliving.com`（`pull-flv-f26.douyinliving.com`(4)，firefox；判据 4 `douyin*` 命名族，抖音直播 FLV 拉流）。
    - 「腾讯云」追加 `tlivesource.com`（`mlvbdc.live.`(2) + `webrtc-signal-scheduler.`(2)，DoH SOA `ns-tel1.qq.com. webmaster.qq.com.`）+ `tlivedns.com`（`sdkconfig.tlivedns.com`(2)，DoH NS `ns3/ns4.dnsv5.com` 即腾讯 DNSPod 企业版）——同 `tlive*` 族，与既有 `tlivesdk.com` 同组（判据 2/4）。
    - 新组「国内平台 / CDN 杂项（2026-12-06 漏网之鱼补录）」`ndcpp.com`（`vc-gate-edge.ndcpp.com`(4)，firefox；RDAP 注册商 eName + NS `vip3/vip4.alidns.com`，子域全为 `vc-brain` / `vc-gate` / `vc-mirror` 音视频网关族，anti-AD issue #1031 记录出现场景为「抖音播放的时候」；首页 502 无端点）——国内音视频网关 CDN，按国内杂项归直连。
  - **`proxy.yaml`（+2，payload 1176 → 1178）**：「政府 / 教育 / 其他」组内 `duolingo.com` 后追加 `duolingo.cn`（`ios-api-2.duolingo.cn`(34)，oc-cn-domain；判据 1 BRAND-ANCHOR 同标签 TLD 变体，DoH NS `vip3/vip4.alidns.com`；按 2026-12-03 口径「厂商归属优先于 .cn 一刀切」，跟随锚点 `duolingo.com` 同组走代理）。新组「海外站点 / 服务（2026-12-06 漏网之鱼补录）」`customeriomail.com`（`userimg-assets.customeriomail.com`(1)，进程 Mail；DoH NS 四段 `awsdns`，Customer.io 营销邮件图片资源域，无国内实证 → 海外杂项归代理）。
  - **`google.yaml`（+1，payload 103 → 104）**：「Google Cloud Run」组追加 `cloudfunctions.net`（`us-central1-propane-fusion-170222.cloudfunctions.net`(8)，mm；GCP Cloud Functions 共享域，根路径 404；参照 2026-10-22 `a.run.app` → `run.app` 全域扩域先例整域归代理）。
- 未收录及原因（5 个公网裸 IP，均按判据 7「同厂商 IP 分组已存在」判断，不补录）：
  - `47.246.103.9`（47.235.x）：ARIN `NET-47-235-0-0-1` Alibaba Cloud LLC。库内阿里云 IP 组仅「Aliyun HK」（香港段），地域语义不符，单 `/32` 无意义 → 不补录。
  - `47.246.103.10`（160.41.x）：ARIN BT Americas, Inc.，库内无 BT 的 `IP-CIDR` 分组锚点 → 不补录。
  - `160.41.45.8`（32.x）：ARIN AT&T Enterprises, LLC，无对应 IP 分组 → 不补录。
  - `32.111.217.41` / `64.151.239.40`（64.151.192.x）：ARIN In2net Network Inc.，无对应 IP 分组 → 不补录。
- 整批跳过：covered 35 主域（阿里 / 房产系 `lianjia.com` / `fang.com` / `focus.cn` / `szhome.com` / `qfang.com` / `kujiale.com` / `yiche.com` / `58.com` / `bendibao.com`；文档 / 行业站 `book118.com` / `doc88.com` / `co188.com` / `zhulong.com` / `cnki.com.cn` / `archcy.com`；门户 / 搜索 / 公共服务 `so.com` / `sogou.com` / `southcn.com` / `kaipuyun.cn` / `huilan.com`；微信系 `qpic.cn` / `qlogo.cn` / `weixin.com` / `wechatpay.cn` / `servicewechat.com`；海外 `getlimy.ai` / `pake.run` / `salesforce.com` / `libuv.org` / `navi-lang.org` / `captcha-delivery.com` / `datadome.co` / `ldstatic.com` / `smjcdh.top` / `rsproxy.cn`——其中 `oc-cn-domain` 命中的微信 / 阿里 / 房产系多为既有 `DOMAIN-SUFFIX` 已覆盖，属规则集先于本地 yaml 匹配的预期现象）；skip-list 命中 14 项（`aswpsdkeu.com` 广告 SDK 欧盟端点 + `this-url-does-not-exist-*.invalid` RFC 2606 探针 13 个）自动跳过。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` 新增 0，skip-list `skip` 新增 0）。
- 自检结果：`find_duplicates.py` 扫描 20 文件，文件内重复 0；跨文件重复 1 条 `DOMAIN-SUFFIX,ibkr.com.cn`（`direct.yaml` + `ibkr.yaml`）——**非本轮引入**，系 2026-12-03 `.cn` 迁移与提交 `7262538` 在 `ibkr.yaml` 补录该规则的叠加结果，属既有历史重复（旧基线 `settings.crashlytics.com` 已在此前轮次消除），本轮不动、留待后续统一收敛；`yaml.safe_load` 校验 `direct.yaml`（payload 569）/ `proxy.yaml`（1178）/ `google.yaml`（104）全部通过。
- Git：main 提交（`direct.yaml` + `proxy.yaml` + `google.yaml` + `changelog.md` + `DUPLICATES.md` + `duplicates.json`）→ push → 校验 `0  0`。

## 2026-12-05 漏网之鱼归类：12-03 遗留 + 12-04 两批日志 46 条规则补录 + 1 项不归类裁决（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-12-03_08-45-01`（`clashx.log` / `clashx_core_03_08-49-29.log` / `clashx_core_03_08-55-25.log` / `clashx_core_03_12-58-51.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，12-04 轮已 `cp -R` 但未完成处理，本轮续跑）与 `log/clashx-meta-log/2026-12-04_08-26-38`（`clashx.log` / `clashx_core_04_08-26-50.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，本轮 `cp -R` 自 `~/.config/clash.meta/logs` 只读复制，未 mv/rm 源目录）。同步准备：`git fetch` 后与远程双向 `0  0`，工作区仅 `config.yaml` 未跟踪。
- 提取量：两批分别候选 195 个（`match Match` 50 / `oc-cn-domain` 145）与 52 个（`match Match` 13 / `oc-cn-domain` 39），合计 247 个；主域归并后 100 个；公网裸 IP 2 个（`8.8.8.8` / `1.1.1.1`，均已被 `google.yaml:14` / `proxy.yaml:152` 覆盖）；skip-list 命中 8（`amplitude.com` / `msft.com` ×2 / `freeonlineapps.net` / `hisball.com` ×2 / `tronlit.com` / 本轮新增 `aswpsdkeu.com`）；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定：covered 53 / uncovered 47（brand-anchor 7：`163.com`、`netease.com`、`exa.ai`、`grep.app`、`metacubex.one`、`nic.co`、`geotrust.com`）。
- 补录明细（46 条规则，3 文件）：
  - **`direct.yaml`（+36，payload 524 → 560）**：
    - 「国内房产 / 家居 / 生活服务」新组（+10）：`lianjia.com` / `fang.com` / `focus.cn` / `focus-img.cn` / `szhome.com` / `qfang.com` / `kujiale.com` / `yiche.com` / `58.com` / `bendibao.com`。依据：首页 title 与直连探测实证（链家「北京链家网」与既有 `ke.com` 贝壳同集团；房天下 `news.fang.com` ×7；搜狐焦点 `focus.cn` + 图片 CDN `focus-img.cn`；深圳房地产信息网 `anju.szhome.com`；365淘好房/Q房网 `dict-oss.qfang.com` ×31；酷家乐 3D 云设计；易车 `news.yiche.com` ×7；58 同城 `sz.58.com` ×6；本地宝直连 202）。
    - 「国内文档分享 / 学术 / 行业社区」新组（+7）：`book118.com`（E 书联盟）/ `doc88.com`（道客巴巴）/ `co188.com`（土木在线）/ `zhulong.com`（筑龙网）/ `cnki.com.cn`（知网空间）/ `duifene.com`（对分易）/ `archcy.com`（建筑畅言网，RDAP NS `VIP1/VIP2.ALIDNS.COM` + title 实证）。
    - 「国内门户 / 搜索 / 公共服务」新组（+7）：`so.com`（360 搜索 `www.so.com` ×102 + `qcaptcha.so.com` ×12，与既有奇虎 360 组同厂）/ `sogou.com`（搜狗）/ `southcn.com`（南方网）/ `kaipuyun.cn`（开普云，title「AGI 时代全栈 AI 产品服务提供商」）/ `huilan.com`（中科汇联，RDAP 阿里云 HiChina + `DNS1/2.HICHINA.COM`）/ `szgas.com.cn` / `hygj.cn`（后两者为 `.cn`，按用户 2026-10-28 裁定归 `direct.yaml`；`hygj.cn` 站点无响应，仅记域名后缀裁定）。
    - 既有组追加（+12）：字节系 CDN 组 `byted-static.com`（判据 4 `byte*` 命名族，`unpkg.byted-static.com` ×1）；抖音/头条组 `toutiaoimg.com`（`p3-sign` ×2）+ `toutiaostatic.com`（`lf-dw` ×8）；腾讯静态资源组 `idqqimg.com`（`report.idqqimg.com` ×32，WorkBuddy 进程）；开发工具/镜像加速组 `rsproxy.cn`（字节赞助 Rust crates 镜像，`rustup-init` 进程，title「RsProxy」）；开源项目组 `pake.run`（tw93/Pake 官网，直连 200/2.2s）+ `navi-lang.org`（denisidoro/navi，200/1.5s）+ `libuv.org`（`dist.libuv.org` ×6，200/1.4s）；网易门户组 `house.163.com` + `cache.netease.com`（判据 8：既有 `www.163.com` / `api.iplay.163.com` / `hz.netease.com` 精确规则不覆盖 `xf/sz.house.163.com` 与 `img3/img4.cache.netease.com`，故不扩主域、只补子域）；证书验证组 `cacerts.geotrust.com`（`trustd` 证书校验，与同组 `cacerts.digicert.com` 同类）；域名查询/RDAP 组 `DOMAIN,rdap.nic.co`（判据 1，同族已有 `whois.nic.io` / `rdap.nic.me`）。
  - **`proxy.yaml`（+9，payload 1167 → 1176）**：OpenCode Zen 组 `exa.ai` / `grep.app`（判据 1 BRAND-ANCHOR，同组已有 `mcp.exa.ai` / `mcp.grep.app`）；机器人验证组 `datadome.co` / `captcha-delivery.com`（DataDome 反 bot 风控，`api-js.datadome.co` ×4 + `geo.captcha-delivery.com` ×1，RDAP Amazon Registrar + AWS NS，与同组 hcaptcha / arkoselabs 同类）；IP综合测试组 `metacubex.one`（判据 1，同组已有 `wiki.metacubex.one`）；代理/VPN 组 `veepn.com`（RDAP NameCheap + Cloudflare NS）；Linux 社区组 `ldstatic.com`（判据 2 同厂商兄弟域：`linux.do` 论坛静态 CDN，`cdn.ldstatic.com` ×7）；末尾新组「海外站点 / 服务（2026-12-05 补录）」`salesforce.com`（直连超时 000）+ `getlimy.ai`（RDAP GoDaddy + AWS NS，直连超时）。
  - **`streaming.yaml`（+1，payload 55 → 56）**：netflix 组 `nflxvideo.net`（Netflix Open Connect 视频 CDN，`ipv4-c034~c205` hkg/sin/fra 节点共 19 次）。
- 未收录及原因（1 项裁决，写入 skip-list `skip`）：
  - `aswpsdkeu.com`：广告 / 追踪类（命名 `as+wpsdk+eu` 即 WPS 广告 SDK 欧盟端点；US 托管、MarkMonitor 注册、首页 403、无 title），按「广告/追踪类整批不落盘」只记录不落盘。
  - 主域不扩宽（判据 8 精确主机规则 ≠ 主域覆盖，与 2026-10-21 `163.com` 裁决一致）：`163.com`（只补 `house.163.com`）、`netease.com`（只补 `cache.netease.com`）、`nic.co`（只补 `rdap.nic.co`）、`geotrust.com`（只补 `cacerts.geotrust.com`）。
- 整批跳过：covered 53 主域（微信/腾讯系 `qlogo.cn` / `qpic.cn` / `qq.com` / `qq.com.cn` / `weixin.com` / `weixinbridge.com` / `servicewechat.com` / `wechat.com`；B 站系 `bilibili.com` / `hdslb.com` / `bilivideo.com` / `bilivideo.cn` / `biliimg.com` / `biligame.com`；字节 `workbuddy.ai` / `mchost.guru` / `trae.cn` / `byted-static` 之外已覆盖项；飞书 `feishu.cn`；AI 工具 `tgalileo.com` / `hf.space` / `openrouter.ai` / `usemagpie.ai` / `models.dev` / `sensenova.cn` / `opencode.ai` / `codebuddy.ai` / `agnes-ai.com` / `agnes-ai.cn` / `tavily.com`；`autonavi.com` / `jsdelivr.net` / `githubusercontent.com` / `googlevideo.com` / `youtube.com` / `ytimg.com` / `alicdn.com` / `digicert.cn` / `solseed.cn` / `mountaintoys.cn` / `yirujs.com` / `inputsource.pro` / `interactivebrokers.com` / `ibkr.com` / `zainvest.group` / `zaticdn.com` / `zajourney.com` / `etdsinfo.com` / `esheep.com` / `identitydigital.services` / `crt.sh` / `rdap.org` / `verisign.com` / `modelscope.cn`——其中 `oc-cn-domain` 命中的微信 / B 站 / 腾讯系主域多为既有 `DOMAIN-SUFFIX` 已覆盖，属规则集先于本地 yaml 匹配的预期现象）；skip-list 命中 8 项（`amplitude.com` 广告、`msft.com` 停放待售、`freeonlineapps.net` 广告、`hisball.com` / `tronlit.com` 无主端点、本轮新增 `aswpsdkeu.com`）自动跳过。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` 新增 0）。skip-list 新增 `skip` 1 行（`aswpsdkeu.com`）。**AGENTS.md「已裁决结论」清单同步延后**（受保护文件，automation 轮不可写，待交互式会话第 0 节对齐）。
- 自检结果：`find_duplicates.py` 跨文件重复 0 / 文件内重复 0，退出码 0（`DUPLICATES.md` / `duplicates.json` 已重生成，无新增）；`yaml.safe_load` 校验 `direct.yaml`（payload 560）/ `proxy.yaml`（1176）/ `streaming.yaml`（56）全部通过。
- Git：main 提交（`direct.yaml` + `proxy.yaml` + `streaming.yaml` + `skip-list.txt` + `changelog.md` + `DUPLICATES.md` + `duplicates.json`）→ push → 校验 `0  0`。

## 2026-12-03 结构重构：cn-global.yaml 并入 proxy.yaml 并改名 ibkr.yaml，us.yaml 的盈透规则拆出（手动）

- 背景：`cn-global.yaml`（海外 / 国际版服务：Steam、腾讯海外 AI、ModelScope 国际版、字节海外 Trae/TikTok/Lark/BytePlus）内容已较杂，按用户指令整体并入 `proxy.yaml`；原文件 `git mv` 改名 `ibkr.yaml`，专放盈透 Interactive Brokers；`us.yaml` 里的盈透规则（`interactivebrokers.com.hk` / `interactivebrokers.com` / `ibkr.com`）拆出归入 `ibkr.yaml`。
- 迁移明细：
  - `cn-global.yaml`（24 条 payload）→ `proxy.yaml`：整块追加至 `proxy.yaml` 顶部（`payload:` 之后、原「机场订阅」组之前），按 us.yaml 惯例带「以下为原 cn-global.yaml 内容（2026-12-03 并入）」来源注释，原有 Steam / 腾讯 / 阿里 / 字节四个分组标题与规则顺序零改动。`proxy.yaml` 1143 → 1167 条（+24）。
  - `cn-global.yaml` → `git mv ibkr.yaml`：规则清空后 `ibkr.yaml` 仅剩 `payload:` 根键（`git mv` 沿用旧内容，改名后单独清空）。
  - `us.yaml`（69 → 66 条，−3）：删除「券商」组下的盈透三条 `DOMAIN-SUFFIX,interactivebrokers.com.hk` / `interactivebrokers.com` / `ibkr.com`，原位留注释「盈透（2026-12-03 拆出至 ibkr.yaml）」。
  - `ibkr.yaml` 新增「盈透 Interactive Brokers（2026-12-03 自 us.yaml 拆出）」组，3 条。
- 同步文档：`README.md` 规则文件表删除 `cn-global.yaml` 行、新增 `ibkr.yaml` 行、`us.yaml` 行去掉「盈透」（改「Chase、嘉信、PayPal、Wise 等」）。`config.yaml`（运行配置副本）按 CDN URL 引用，不含本地文件名，无需改动。
- 自检结果：`find_duplicates.py` 跨文件重复 0 / 文件内重复 0，退出码 0（`DUPLICATES.md` / `duplicates.json` 已重生成，基线无新增）；`yaml.safe_load` 校验 `proxy.yaml`（payload 1167）/ `us.yaml`（66）/ `ibkr.yaml`（3）全部通过。
- Git：main 提交（`proxy.yaml` + `us.yaml` + `git mv` 的 `ibkr.yaml` + `README.md` + `changelog.md` + `duplicates.json`）→ push → 校验 `0 0`。

## 2026-12-03 漏网之鱼归类：昨日 12-02 两批日志 18 主域补录 + 5 项不归类裁决（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-12-02_08-58-08`（`clashx.log` / `clashx_core_02_08-58-18.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`）与 `log/clashx-meta-log/2026-12-02_22-53-03`（同名四文件，core 为 `clashx_core_02_22-53-09.log`），均为昨日日期前缀，`cp -R` 自 `~/.config/clash.meta/logs` 只读复制（未 mv/rm 源目录）。同步准备：`git fetch` 后与远程双向 `0  0`，工作区仅 `config.yaml` 未跟踪 + 一个历史遗留的 `automations/*/memory.md` 删除态（非本轮改动，未暂存）。
- 提取量：两批分别候选 87 个（`match Match` 44 / `oc-cn-domain` 43）与 39 个（`match Match` 7 / `oc-cn-domain` 32），合计 126 个；主域归并后 68 个；公网裸 IP 7 个（`1.1.1.1` / `8.8.8.8` / `1.0.0.1` / `8.8.4.4` / `23.235.42.1`）；skip-list 命中 9（全部为 `appsflyersdk.com` / `perimeterx.net` / `hisball.com` 历史裁决项）；manual 命中 0；伪域名 8、探针 0、私有 IP 0。
- `check_coverage` 判定：covered 44 / uncovered 23（brand-anchor 2：`alidns.com` → `dns.alidns.com`、`centralnic.com` → `rdap.centralnic.com`）。
- 补录明细（18 条规则，3 文件）：
  - **`direct.yaml`「CDN / 证书 / DNS」**：`alidns.com`。命中 `57290.alidns.com`(1)，`oc-cn-domain`。判据 1 BRAND-ANCHOR——同组已有 `dns.alidns.com`（`:119`），`57290.alidns.com` 不被该子域规则覆盖，故补父域 `DOMAIN-SUFFIX,alidns.com`（阿里云 DNS 解析，同服务同组）。
  - **`direct.yaml`「国内 AI 平台」**：`esheep.com`。命中 `e17962d5cstx.esheep.com`(2)，`oc-cn-domain`。eSheep 为国内 AIGC 在线画图社区（多源检索一致）；DoH CNAME `esheep.com.w.alikunlun.com`（阿里 CDN）、子域 `eo.dnse2.com`（腾讯 EdgeOne）、RDAP 注册商阿里云 HiChina、NS `light/quiet.dnspod.net`——国内可直连 AI 服务，归 `direct.yaml`。
  - **`hk.yaml`「ZA Group」**（+3）：`zainvest.group` / `zaticdn.com` / `zajourney.com`。命中 `bank-stock.zainvest.group`(2)+`bank-sbsmarket.zainvest.group`(1)、`cdn.zaticdn.com`(26)+`alicdn.zaticdn.com`(1)、`appmon-prd`(3)+`integrate-appgw`(2)+`skywalking`(2)+`webmon-prd`(2)。依据：三域 TLS 证书主体均为 `C=HK, O=ZhongAn Technologies International Group Limited`（众安国际），与同组既有 `DOMAIN-SUFFIX,za.group` 同厂商；`bank-stock` 接口返回繁體中文「資源不存在」，与 ZA Bank 投资服务一致。
  - **`hk.yaml`「ET Net 經濟通」新组**（+1）：`etdsinfo.com`。命中 `bochk01.etdsinfo.com`(6)+`bochk02.etdsinfo.com`(3)。依据：`bochk01.gslb2.etdsinfo.com` TLS 证书 `O=ET Net Limited, CN=*.etnet.com.hk`（香港經濟通），子域为各银行实例（`bochk` 前缀＝中银香港，与同文件 `bochk.com` 呼应）；多银行共用的香港金融数据域，整体走香港组。
  - **`proxy.yaml`「漏网之鱼（2026-12-03 补录）」新组**（+12）：`alchemer.com` / `boltdns.net` / `brightcove.com` / `cnbc.com` / `efty.com` / `expo.dev` / `finchat.io` / `jquery.com` / `liveperson.net` / `lpsnmedia.net` / `morningstar.com` / `trefis.com`。依据：全部无国内实证（RDAP 注册商 101domain / Amazon Registrar / Network Solutions，NS 为 AWS / Akamai / Network Solutions），按 AGENTS.md「海外杂项归 `proxy.yaml`」处理。其中 `boltdns.net`＋`brightcove.com` 为 Brightcove 主域与其 CDN 的成对关系（命中 `cf-images.us-east-1.prod.boltdns.net`），`lpsnmedia.net`＋`liveperson.net` 为 LivePerson 静态 CDN 与主域成对关系，两组各按判据 2 兄弟域同批收录。
- 未收录及原因（5 项裁决，全部写入 skip-list `skip`）：
  - **`msft.com`**（重要，避免误判）：命中 `msft.com`(3)+`www.msft.com`(7)，进程 `firefox`。**不是微软**——RDAP NS 为 `NS1/NS2.EFTYDNS.COM`，SOA 主域 `hostmaster.msft.com` 在 eftydns，HTTP 首页标题「MSFT.com might be for sale. Request the price today.」，即 Efty 域名交易平台的**停放待售域名**。按无服务端点不归类。
  - `braze.com` / `evidon.com` / `we-stats.com`：广告 / 追踪类（Braze 营销推送 SDK、Evidon 广告同意与测量、网站统计追踪），按「广告/追踪类整批不落盘」只记录不落盘。
  - `centralnic.com`：唯一命中为 `rdap.centralnic.com`(1)，进程 `curl`，该精确主机已由 `direct.yaml:342` 的 `DOMAIN,rdap.centralnic.com` 覆盖（判据 8 精确主机≠主域），主域为注册局运营方站点无服务端点，不补录父域。
  - 裸 IP `23.235.42.1`（`23.235.42.1`，进程 `firefox`）：Fastly 共享边缘 IP，本库无 Fastly 的 `IP-CIDR` 分组锚点（判据 7 不满足），单 /32 无意义，不补录；其余 4 个公网 IP 均已被 `proxy.yaml:79-80` / `google.yaml:14-15` 覆盖。
- 整批跳过：covered 44 主域（微信系 `qlogo.cn` / `qpic.cn` / `weixin.com` / `weixinbridge.com` / `servicewechat.com` / `qq.com` / `qq.com.cn`；B 站系 `bilibili.com` / `hdslb.com` / `bilivideo.com`；字节 `bdimg.com`；飞书 `feishu.cn`；AI 与工具 `hf.space` / `openrouter.ai` / `usemagpie.ai` / `models.dev` / `agnes-ai.com` / `agnes-ai.cn` / `sensenova.cn` / `opencode.ai` / `tavily.com`；`jsdelivr.net` / `trae.cn` / `mchost.guru` / `yirujs.com` / `99uri.com` / `geetest.com` / `ipip.net` / `digicert.cn` / `autonavi.com` / `githubusercontent.com` / `wise.com` / `inputsource.pro` / `intensedebate.com` / `lexica.art` / `mybrowseraddon.com` / `webbrowsertools.com` / `webextension.org` / `smjcdh.top`；RDAP / 注册局 `rdap.org` / `verisign.com` / `iana.org` / `publicinterestregistry.org`——其中 `oc-cn-domain` 命中的微信 / B 站 / 腾讯系主域多为既有 `DOMAIN-SUFFIX` 已覆盖，属规则集先于本地 yaml 匹配的预期现象）；skip-list 命中 9 项（`appsflyersdk.com` 7 子域 / `perimeterx.net` / `hisball.com`）历史已裁决，自动跳过。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` 新增 0）。skip-list 新增 `skip` 5 行（`msft.com` / `braze.com` / `evidon.com` / `we-stats.com` / `centralnic.com`）。**AGENTS.md「已裁决结论」清单同步延后**（受保护文件，automation 轮不可写，待交互式会话第 0 节对齐）。
- 自检结果：`find_duplicates.py` 跨文件重复 0 / 文件内重复 0，退出码 0（`DUPLICATES.md` / `duplicates.json` 已同步更新）；`yaml.safe_load` 校验 `direct.yaml`（payload 524）/ `hk.yaml`（40）/ `proxy.yaml`（1143）全部通过。
- Git：main 提交（`direct.yaml` + `hk.yaml` + `proxy.yaml` + `skip-list.txt` + `changelog.md` + `DUPLICATES.md` + `duplicates.json`）→ push → 校验 `0  0`。

## 2026-12-03 规则回迁：5 个厂商 / 地区文件的 .cn 规则恢复原位（手动）

- 背景：上一轮把全部 `.cn` 规则迁入 `direct.yaml`，后经评估，厂商自有规则（Apple / Google / 微软 / 微信）与 LAN 路由器后台仍应留在原文件、走各自策略组，不随 `.cn` 后缀一刀切改直连。本轮把 5 个文件的 16 条规则放回原位，`hk.yaml` / `proxy.yaml` / `us.yaml` 迁入的 7 条保留在 `direct.yaml`。
- 回迁方式：上一轮提交 `fe60583` 对这 5 个文件只删了 `.cn` 行、无其他改动（已用 `git diff fe60583~1 fe60583` 逐文件核实），故直接 `git checkout fe60583~1 --` 恢复整文件，规则顺序与分组注释零改动，比重建插入更稳。
- 回迁明细（16 条）：
  - `apple.yaml` +6 → 「Apple China」：`apple.cn` / `apple.com.cn` / `icloud.com.cn` / `apple-icloud.cn` / `appleicloud.cn` / `icloud-apple.cn`。
  - `google.yaml` +2 → 「Google 核心域名」：`google.cn`；「Google 静态资源 / CDN」：`gstatic.cn`。
  - `lan.yaml` +2 → 「路由器 / 网关本地管理页」：`DOMAIN,tplogin.cn` / `DOMAIN,melogin.cn`。
  - `microsoft.yaml` +3 → 「Microsoft 365」：`outlook.cn`；「Azure / Cloud」：`azure.cn`；「Windows / Update」：`windowslive.cn`。
  - `wechat.yaml` +3 → 「图片 / JSBridge CDN」：`qlogo.cn` / `qpic.cn`；「微信支付」：`wechatpay.cn`。
- `direct.yaml` 同步清理（538 → 522，−16）：删除对应迁入块，并把余下 7 条的 5 个重复分组标题合并为一个「其他」组，避免同名分组散落。保留项：
  - 「券商（长桥 / Longbridge）」：`longbridge.cn`（原 `hk.yaml`）。
  - 「AWS China」：`amazonaws.com.cn`；「Bloomberg」：`bloomberg.cn`；「其他」：`chalungu.cn` / `wheel-size.cn`（原 `proxy.yaml`）。
  - 「Interactive Brokers」：`interactivebrokers.com.cn` / `ibkr.com.cn`（原 `us.yaml`）。
- 最终 `.cn` 规则分布：`apple.yaml` 6 / `google.yaml` 2 / `lan.yaml` 2 / `microsoft.yaml` 3 / `wechat.yaml` 3 / `direct.yaml` 87（含原有 80 + 迁入 7）；`hk.yaml` / `proxy.yaml` / `us.yaml` 本次无改动。
- 判定口径修正：`.cn` 后缀不是"可直连"的充分条件。厂商自有主域（苹果 / 谷歌 / 微软 / 腾讯微信）应跟随厂商归属与既有策略组；`hk` / `proxy` / `us` 那 7 条属无厂商锚点的独立服务，归 `direct.yaml` 保留。此前 AGENTS.md「`.cn` 域名全部归 `direct.yaml`」的口径过宽，实际执行以厂商归属优先。
- 自检结果：`find_duplicates.py` 跨文件重复 0 / 文件内重复 0，退出码 0（扫描 20 个文件）；`yaml.safe_load` 校验 6 个改动文件（`direct.yaml` payload 522 / `apple.yaml` 102 / `google.yaml` 103 / `lan.yaml` 38 / `microsoft.yaml` 75 / `wechat.yaml` 8）全部通过。
- Git：main 提交（5 个源文件 + `direct.yaml` + `changelog.md` + `duplicates.json`）→ push → 校验 `0 0`。

## 2026-12-03 规则迁移：全部 .cn 域名规则并入 direct.yaml（手动）

- 背景：统一 `.cn` 域名归属——`.cn` 域名网络层面可直连，统一归 `direct.yaml`（DIRECT），不再分散在厂商 / 地区文件里走各自策略组。
- 迁移范围：8 个源文件共 23 条 `.cn` 域名规则全部移除，按原分组名追加至 `direct.yaml` 末尾（各带「（.cn 域名迁入，2026-12-03）」来源注释）。`reject.yaml` 的 1269 条 `.cn` 规则不在范围（该文件由 GitHub Actions 每日从 Loyalsoldier 上游自动生成，禁止本地编辑）。
- 迁移明细（源文件 → 分组 → 规则）：
  - `apple.yaml`（96 条，−6）→ 「Apple China」：`apple.cn` / `apple.com.cn` / `icloud.com.cn` / `apple-icloud.cn` / `appleicloud.cn` / `icloud-apple.cn`。
  - `google.yaml`（101 条，−2）→ 「Google 核心域名」：`google.cn`；「Google 静态资源 / CDN」：`gstatic.cn`。
  - `hk.yaml`（36 条，−1）→ 「券商」：`longbridge.cn`（长桥 Longbridge 香港券商；该组其余 `longbridge.com` / `lbkrs.com` 等仍走香港策略组）。
  - `lan.yaml`（36 条，−2）→ 「路由器 / 网关本地管理页」：`DOMAIN,tplogin.cn` / `DOMAIN,melogin.cn`（TP-Link / 水星路由器后台）。
  - `microsoft.yaml`（72 条，−3）→ 「Microsoft China」：`outlook.cn` / `azure.cn` / `windowslive.cn`。
  - `proxy.yaml`（1131 条，−4）→ 「AWS China」：`amazonaws.com.cn`；「Bloomberg」：`bloomberg.cn`；「其他」：`chalungu.cn` / `wheel-size.cn`。
  - `us.yaml`（69 条，−2）→ 「Interactive Brokers」：`interactivebrokers.com.cn` / `ibkr.com.cn`。
  - `wechat.yaml`（5 条，−3）→ 「QQ / 腾讯」：`qlogo.cn` / `qpic.cn`；「微信支付」：`wechatpay.cn`。
- 结果：`direct.yaml` 515 → 538 条（+23）；源文件均无 `.cn` 规则残留（已用 `git ls-files` 全量复查确认）。
- 功能影响提示（预期内，但值得知道）：上述域名从原策略组改为 DIRECT 直连，其中 `longbridge.cn`（原香港券商）、`amazonaws.com.cn`（AWS 中国宁夏区）、`azure.cn`（原微软）等原先走代理；若后续出现访问异常，需回查这几条的直连稳定性。
- 自检结果：`find_duplicates.py` 跨文件重复 0 / 文件内重复 0，退出码 0（扫描 20 个文件）；`DUPLICATES.md` 本次无改动（0 条状态沿用上一轮提交 `71c0de4`，AGENTS.md 记载的基线 1 条 `settings.crashlytics.com` 重复已在那轮消除，`duplicates.json` 仅因规则集变化重生成）；`yaml.safe_load` 校验 9 个涉及文件（`direct.yaml` payload 538 / `apple.yaml` 96 / `google.yaml` 101 / `hk.yaml` 36 / `lan.yaml` 36 / `microsoft.yaml` 72 / `proxy.yaml` 1131 / `us.yaml` 69 / `wechat.yaml` 5）全部通过。
- Git：main 提交（`direct.yaml` + 8 个源文件 + `changelog.md` + `duplicates.json`）→ push → 校验 `0 0`。

## 2026-12-02 规则优化：google.yaml / proxy.yaml 去冗余与格式整理（手动）

- 背景：`dns.yaml` 删除后，工作区里 `google.yaml` / `proxy.yaml` 留有未提交的裸 IP 规则（`8.8.8.8` / `8.8.4.4` / `1.1.1.1`，无 `/32`），与文件内既有 `/32` 规则重复；本次一并清理。
- `google.yaml`（工作区 107 → 103；相对 HEAD 105 → 103）：
  - 移除重复裸 IP `IP-CIDR,8.8.8.8` / `8.8.4.4`（同文件已有 `/32`）。
  - 移除一条被同文件更宽 `/19` 网段覆盖的 `/32` 规则。
  - 移除被 `googleapis.com` 覆盖的 `youtubei.googleapis.com`。
  - 结构整理：删除顶部过时的分组目录与编号注释；`withgoogle.com` / `osv.dev` 归入「其他 Google 服务」；将广告/分析、下载/崩溃分析、静态资源、服务端点、验证码、Chrome 拆为独立分组；`Gemini CLI` 组更名「Gemini CLI / Google 图片 CDN」；统一分组标题格式、清理行尾空白与组内空行。
- `proxy.yaml`（工作区 1136 → 1135；相对 HEAD 规则集无增删）：
  - 移除重复裸 IP `IP-CIDR,1.1.1.1`（同文件已有 `/32`）；Ubuntu 组内另一条裸 IPv4 规范为 `/32`。
  - 修正分组标题：`##### Adgruad` → `AdGuard`、`##### 密码管理器` → `密码管理器`、`# Kwrt` / `# ubuntu` / `# Nodejs` / `# royal TSX` 去除多余 `#` 并规范大小写。
  - 删除空分组「不能直连，也就是被墙的」「机场(订阅)」；「Cloud Hosting」+「免费版」合并；第二个重名「Cloud Server」组（仅 `nvidia.com`）更名为「NVIDIA」。
  - 统一分组标题格式（补 `===` 前空格）、整理组间空行。
- 自检结果：`find_duplicates.py` 跨文件重复 0 / 文件内重复 0，退出码 0（扫描 20 个文件）；`yaml.safe_load` 校验 `google.yaml`（payload 103）/ `proxy.yaml`（payload 1135）通过；规则集对比 HEAD：`google.yaml` 仅少 1 条被 `/19` 覆盖的 `IP-CIDR` 与 1 条被 `googleapis.com` 覆盖的域名，`proxy.yaml` 规则集无增删；`check_coverage` 复核 9 个抽样域名/IP 全部 COVERED。
- Git：main 提交（`google.yaml` + `proxy.yaml` + `changelog.md` + `duplicates.json` + `DUPLICATES.md`）→ push → 校验 `0  0`。

## 2026-12-02 规则合并：us-bank / us-broker / us-payment → us.yaml，删除 dns.yaml（手动）

- 变更内容：
  - `us-bank.yaml` 用 `git mv` 改名为 `us.yaml`（52 条规则，保留原「全国性大行 / 大型地区银行 / 知名线上银行」3 个分组）。
  - `us-broker.yaml`（15 条）与 `us-payment.yaml`（4 条）原样追加至 `us.yaml` 末尾，各加来源分隔注释；两个源文件删除。合并后 `us.yaml` payload 52 + 15 + 4 = 71 条。
  - `dns.yaml` 删除。说明：工作区中的 `dns.yaml` 已被清空（仅剩 `payload:`），HEAD 版本原有 3 条规则 `IP-CIDR,8.8.8.8,no-resolve` / `IP-CIDR,8.8.4.4,no-resolve` / `IP-CIDR,1.1.1.1,no-resolve`；这些地址已分别被 `google.yaml`（`8.8.8.8/32`、`8.8.4.4/32`）与 `proxy.yaml`（`1.1.1.1/32`）的既有规则覆盖，删除不造成覆盖缺口。工作区另有未提交的 `google.yaml` / `proxy.yaml` 改动（把上述裸 IP 规则加入两文件），不属于本次提交内容。
- 合并方式：保留原分组注释头与规则顺序；合并前跨文件重复 0，合并后文件内重复 0。
- 同步更新：README 规则表移除 `dns.yaml` / `us-bank.yaml` / `us-broker.yaml` / `us-payment.yaml` 四行，新增 `us.yaml` 一行；AGENTS.md 命名示例改用 `cn-global.yaml`，PayPal 存放位置改为 `us.yaml`。
- 运行配置提示：`config.yaml` 副本仍保留 `us-broker` rule-provider 与 `RULE-SET,us-broker,美国券商`；CDN 上的 `us-broker.yaml` 删除后该 provider 刷新会 404，实际运行配置需改为引用 `us.yaml`（或移除该 provider 与规则）。
- 自检结果：`find_duplicates.py` 跨文件重复 0 / 文件内重复 0，退出码 0（扫描 20 个文件）；`yaml.safe_load` 校验 `us.yaml`（payload 71）通过；`check_coverage` 复核 `chase.com` / `paypal.com` / `wise.com` / `firstrade.com` / `schwab.com` / `squarecdn.com` 全部 COVERED 于 `us.yaml`。
- Git：main 提交（`us.yaml`（由 us-bank 改名）+ 删除 `us-broker.yaml` / `us-payment.yaml` / `dns.yaml` + `README.md` + `AGENTS.md` + `changelog.md` + `duplicates.json` + `DUPLICATES.md`）→ push → 校验 `0  0`。

## 2026-12-02 规则合并：youtube.yaml 并入 google.yaml（手动）

- 变更内容：`youtube.yaml` 全部 9 条规则（5 个分组）追加至 `google.yaml` 末尾，分组注释头由 2 空格缩进归一为 0 列；原 `youtube.yaml` 删除。合并后 `google.yaml` payload 96 + 9 = 105 条。
- 合并方式：保留原分组注释头与规则顺序；合并前跨文件重复 0，合并后文件内重复 0。
- 备注：`DOMAIN-SUFFIX,youtubei.googleapis.com` 已被同文件既有 `DOMAIN-SUFFIX,googleapis.com` 覆盖（遮蔽关系，`check_coverage` 同时列出两条），为保持原样未删除；`DOMAIN-SUFFIX,youtube` 为单标签规则，与 `google.yaml` 既有 `goog` / `google` 同形态，原样保留。
- 同步更新：README「规则文件」表移除 `youtube.yaml` 行、`google.yaml` 说明补「含 YouTube」；skill 分类表「特定领域服务」示例移除 `youtube.yaml`。
- 运行配置提示：`config.yaml` 副本仍保留 `youtube` rule-provider 与 `RULE-SET,youtube,Youtube`（含 Youtube 策略组）；CDN 上的 `youtube.yaml` 删除后该 provider 刷新会 404，实际运行配置需自行移除该 provider 与规则（或改为引用 `google.yaml`）。
- 自检结果：`find_duplicates.py` 跨文件重复 0 / 文件内重复 0，退出码 0；`yaml.safe_load` 校验 `google.yaml`（payload 105）通过；`check_coverage` 复核 6 个域名（`youtube.com` / `googlevideo.com` / `ytimg.com` / `youtu.be` / `redirector.c.youtubeeducation.com` / `youtubei.googleapis.com`）全部 COVERED 于 `google.yaml`。
- Git：main 提交（`google.yaml` + 删除 `youtube.yaml` + `README.md` + `.agents/skills/fill-domains-from-log/SKILL.md` + `changelog.md` + `duplicates.json` + `DUPLICATES.md`）→ push → 校验 `0  0`。

## 2026-12-02 规则合并：cn.yaml 整体并入 direct.yaml（手动）

- 变更内容：`cn.yaml` 全部 198 条规则（47 个分组）原样追加至 `direct.yaml` 末尾，新增分隔注释「以下为原 cn.yaml 内容（2026-12-02 并入）：中国大陆可直连站点」；原 `cn.yaml` 删除。合并后 `direct.yaml` payload 317 + 198 = 515 条。
- 合并方式：保留原分组注释头与规则顺序，未重排；合并前两文件跨文件重复 0，合并后文件内重复 0。
- 同步更新：README「规则文件」表移除 `cn.yaml` 行、`direct.yaml` 说明补「中国大陆站点」；AGENTS.md「国内厂商规则并入 cn.yaml」补记后续整体并入 `direct.yaml`；skill 活文档中指向 `cn.yaml` 的表述同步更新（`fill-domains-from-log` 分类表改为 `direct.yaml`；`fill-issues-domain` 的 `verify-landing` 示例参数改为 `direct.yaml`、`closure-and-commit` 与 `evidence-collection` 的 `cn.yaml` 示例/注释同步调整）。
- 运行配置提示：当前 `config.yaml` 副本未引用 `cn.yaml`（国内侧使用 `RULE-SET,oc-cn-domain`），无需改动。
- 自检结果：`find_duplicates.py` 跨文件重复 0 / 文件内重复 0，退出码 0；`yaml.safe_load` 校验 `direct.yaml`（payload 515）通过；`check_coverage` 抽样 7 个域名（`baidu.com` / `qq.com` / `bilibili.com` / `modelscope.cn` / `10086.cn` / `tianditu.gov.cn` / `xhscdn.com`）全部 COVERED 于 `direct.yaml`；`verify_landing.py` 示例命令实测退出码 0。
- Git：main 提交（`direct.yaml` + 删除 `cn.yaml` + `README.md` + `AGENTS.md` + `.agents/skills/` 5 个文件 + `changelog.md` + `duplicates.json` + `DUPLICATES.md`）→ push → 校验 `0  0`。

## 2026-12-02 规则合并：fin-tech.yaml 并入 social.yaml（手动）

- 变更内容：`fin-tech.yaml` 唯一规则 `DOMAIN-SUFFIX,tradingview.com` 迁入 `social.yaml` 末尾「TradingView（原 fin-tech.yaml 并入，2026-12-02）」组，原 `fin-tech.yaml` 删除。
- 原因：用户手动指定并入 `social.yaml`（该文件已含道琼斯、财经媒体、交易学习、财经数据 API 等金融类分组）。
- 同步更新：README「规则文件」表移除 `fin-tech.yaml` 行，`social.yaml` 说明补 TradingView；AGENTS.md 命名示例由 `fin-tech.yaml` 改为 `us-payment.yaml`。
- 运行配置提示：`config.yaml`（未跟踪的运行配置副本）仍保留 `fin-tech` rule-provider 与 `RULE-SET,fin-tech,金融科技`；CDN 上的 `fin-tech.yaml` 删除后该 provider 刷新会 404（mihomo 会继续使用本地缓存并报错）。实际运行配置需自行移除该 provider 与规则，TradingView 已由 `social.yaml`（`RULE-SET,social,社媒`）覆盖。
- 自检结果：`find_duplicates.py` 跨文件重复 0 / 文件内重复 0，退出码 0；`yaml.safe_load` 校验 `social.yaml`（payload 45）通过；`check_coverage` 复核 `tradingview.com` → `social.yaml:63` COVERED。
- Git：main 提交（`social.yaml` + 删除 `fin-tech.yaml` + `README.md` + `AGENTS.md` + `changelog.md` + `duplicates.json`）→ push → 校验 `0  0`。

## 2026-12-02 规则迁移：jsdelivr 从 direct.yaml 移入 proxy.yaml（手动）

- 变更内容：`jsdelivr.net` / `jsdelivr.com` 两条 `DOMAIN-SUFFIX` 从 `direct.yaml`「Github 镜像站」组移除，迁入 `proxy.yaml`「云服务 / CDN / 证书」组（按字母序位于 `godaddy.com` 与 `leancloud.com` 之间）。
- 原因：用户手动指定迁移至 `proxy.yaml`。
- 影响：`cdn.jsdelivr.net` 及所有 `*.jsdelivr.net` / `*.jsdelivr.com` 子域由 DIRECT 改为走代理策略组。
- 自检结果：`find_duplicates.py` 跨文件重复 0 / 文件内重复 0，退出码 0；`yaml.safe_load` 校验 `proxy.yaml`（payload 1135）/ `direct.yaml`（317）通过；`check_coverage` 复核 `cdn.jsdelivr.net` / `jsdelivr.net` / `jsdelivr.com` 全部 COVERED 于 `proxy.yaml:254-255`。
- Git：main 提交（`proxy.yaml` + `direct.yaml` + `changelog.md` + `duplicates.json`）→ push → 校验 `0  0`。

## 2026-12-02 漏网之鱼归类：昨日 12-01 日志 9 主域补录（proxy 6 / direct 3）（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-12-01_09-12-00`（昨日日期前缀，`cp -R` 自 `~/.config/clash.meta/logs`，只读源不做 mv/rm；4 个文件：`clashx.log` / `clashx_core_01_09-12-14.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`）。同步准备：`git fetch` 见远程 `0290145..30d6583`（bot 的 `reject.yaml` 自动合并，+4040 行），`pull --rebase` 快进后双向 `0  0`。另：`log/clashx-meta-log/2026-11-30_09-28-58` 为上轮遗留未归档目录，本轮复核其提取结果（85 候选）全部已 COVERED 或属 `nic.*` 主域归并假阳性（精确主机 `whois.nic.*` 已覆盖），确认上轮已补录完毕，仅归档遗漏，本轮补归档。
- 提取量：候选域名 66 个（`match Match` 34 / `oc-cn-domain` 32），主域归并 45 个；公网裸 IP 0；skip-list 命中 1（`skeet.cc.cd` ×2，上轮已裁决无主端点）；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定：covered 36 / uncovered 9（brand-anchor 1 = `catchingnow.cn`）。covered 整批跳过（`hf.space` → proxy.yaml:1245、`openrouter.ai` / `agnes-ai.com` / `agnes-ai.cn` / `sensenova.cn` / `inputsource.pro` / `rdap.org` / `verisign.com` / `registry.co` / `yhgfb-cn-static.com` / `f-droid.org` → direct.yaml、`qlogo.cn` / `qpic.cn` / `weixin.com` / `weixinbridge.com` / `servicewechat.com` → wechat.yaml、`usemagpie.ai` / `models.dev` / `opencode.ai` / `tavily.com` / `catchingnow.com` / `edisoncrackers.com` / `hostinger.com` / `http.cat` / `substack.com` → proxy.yaml、`cravatar.com` / `aibase.com` / `chinaz.com` / `2bulu.com` / `coolapk.com` / `chaitin.cn` / `foxirj.com` / `apollo.auto` / `yoojia.com` / `tianditu.gov.cn` → cn.yaml，均上轮 12-01 补录；本轮日志中大量 `curl(1)` 命中即上轮 RDAP/HTTP 查证流量回显）。
- 补录明细（9 主域 = 9 条 `DOMAIN-SUFFIX`，2 文件）：
  - **`proxy.yaml`「Logitech（2026-10-22 漏网之鱼补录）」组**：`logi.com`。命中 `marketplace.logi.com`(1)，进程 `LogiPluginService`；DoH NS `ns-1/ns-2.logitech.com` 实证罗技自有解析，判据 2 同厂商兄弟域（`logitech.com` / `logitech.io` / `logitechg.com` 已在同组）。
  - **`proxy.yaml`「海外站点 / 服务（2026-12-02 漏网之鱼补录）」新组**（5 个，均无国内实证、NS 为海外解析）：`lexica.art`（`image.lexica.art`(12)+`lexica.art`(2)，firefox；RDAP NameCheap + Cloudflare NS，AI 图像检索/生成站）；`intensedebate.com`（`www.intensedebate.com`(4)，firefox；MarkMonitor + `ns1-3.automattic.com`，首页 title 实证为 Automattic 旗下博客评论服务）；`mybrowseraddon.com` / `webbrowsertools.com` / `webextension.org`（firefox 各 2 次，均 PDR 注册 + Cloudflare NS，首页 title 实证为浏览器扩展目录站）。
  - **`direct.yaml`「国内平台 / CDN 杂项（2026-12-02 漏网之鱼补录）」新组**（3 个）：`99uri.com`（`99uri.com` ×12，`Google Chrome Helper (Aperitif)`；RDAP eName + `vip3/vip4.alidns.com`，A 记录 CNAME 至 `cdngslb.com` 腾讯云 CDN，`oc-cn-domain` 命中，国内平台杂项）；`yirujs.com`（`zz12.yirujs.com`(7)+`zz13.yirujs.com`(1)，firefox；RDAP 阿里云 HiChina + `dns7/dns8.hichina.com`，`oc-cn-domain` 命中，国内静态资源节点）；`catchingnow.cn`（`www.catchingnow.cn`(1)；判据 1 BRAND-ANCHOR 指向 `proxy.yaml` 的 `catchingnow.com`，但 DoH NS `f1g1ns*.dnspod.net` 国内解析且 `oc-cn-domain` 命中，按 AGENTS.md「`.cn` 域名全部归 `direct.yaml`」裁定与 `airbnb.cn` 先例落 `direct.yaml`）。
- 未收录及原因：`skeet.cc.cd`（skip-list 已裁决无主端点/公共免费二级域不可整段收录，自动跳过）；covered 36 主域整批跳过；无新增广告/追踪类、无伪域名/探针族。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list 无新增 `manual`/`skip`）。
- 自检结果：`find_duplicates.py` 跨文件重复 0 / 文件内重复 0，退出码 0（`duplicates.json` 已更新）；`yaml.safe_load` 校验 `proxy.yaml`（payload 1133）/ `direct.yaml`（319）通过；补录后 `check_coverage` 复核 9 个主域全部 COVERED。
- Git：main 提交（`proxy.yaml` + `direct.yaml` + `changelog.md` + `duplicates.json`）→ push → 校验 `0  0`。

## 2026-12-01 漏网之鱼归类：昨日 11-30 日志 36 主域 + 9 精确主机补录 + 1 无主端点裁决（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-11-30_09-28-58`（昨日日期前缀，`cp -R` 自 `~/.config/clash.meta/logs`，只读源不做 mv/rm；4 个文件：`clashx.log` / `clashx_core_30_09-29-33.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`）。同步准备：`git fetch` 见远程 `3465d68..b97fff6`（bot 的 reject.yaml 自动合并，+352 行），`pull --rebase` 快进后双向 `0  0`。
- 提取量：候选域名 86 个（`match Match` 41 / `oc-cn-domain` 45），主域归并 67 个；公网裸 IP 2 个（`1.1.1.1` ×3 / `8.8.8.8` ×2，均已被 `dns.yaml` 覆盖）；skip-list 命中 2（`proigor.com` ×2 / `tronlit.com` ×1，历史已裁决无主端点）；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定：covered 20 / uncovered 46（brand-anchor 36 条对应 16 主域，多为 `rdap.nic.*` 与 `rdap.registry.cloud` 的兄弟域锚点）。
- **本轮证据方法说明（重要）**：本机 `curl --noproxy '*'` 直连探测已不可信——TUN 接管下 `google.com` / `twitter.com` / `youtube.com` 亦返回 200，直连结果无法区分境内境外。故本轮放弃直连探测作为归属证据，改用 DoH NS 查询（`vip*.alidns.com` / `*.hichina.com` / `*.dnspod.net` / `NS*.BAIDU.COM` 等国内解析）+ RDAP 注册商 + 首页 title 三类实证。
- 补录明细（36 个主域后缀 + 9 条精确主机 = 45 条规则，3 文件）：
  - **`cn.yaml`「国内政府 / 公共服务」**：`tianditu.gov.cn`。命中 `t0.tianditu.gov.cn`(48) / `api.tianditu.gov.cn`(9)，类别 `oc-cn-domain`。天地图＝国家地理信息公共服务平台，DoH NS `ns1.hwclouds-dns.com`，国内政府公共服务组。
  - **`cn.yaml`「国内 CDN / 图片」**：`cravatar.com`。命中 `cn.cravatar.com`(6)，类别 `oc-cn-domain`。Cravatar 初认头像＝WP 中国生态的 Gravatar 替代公共头像服务，DoH NS `wpcy.net` + Cloudflare。
  - **`cn.yaml`「开发者工具 / 网络查询」**：`cnnic.cn`。命中 `whois.cnnic.cn`(12)，类别 `oc-cn-domain`，进程 `whois`。CNNIC 是 `.cn` 注册局，与同组 dcloud/itdog/dnspod 同为国内网络查询端点。
  - **`cn.yaml`「厂商官网 / 其他国内站点」**：`2bulu.com` / `aibase.com` / `aibase.cn` / `coolapk.com` / `chinaz.com` / `chaitin.cn` / `foxirj.com`（7 个）。命中 `www.2bulu.com`(52)+`down-files.2bulu.com`(8)+`arcgis.2bulu.com`(2)（两步路户外，NS hichina）、`www.aibase.com`(5)+`csstools.aibase.com`(2)+`news.aibase.com`(1)（AIBase，RDAP eName Technology + NS `DEAN/HORSE.DNSPOD.NET`）、`mcpapi.aibase.cn`(1)（同品牌 `.cn`，判据 1）、`www.coolapk.com`(2)（酷安，NS `ns3/ns4.dnsv3.com`）、`pic.chinaz.com`(3)+`upload.chinaz.com`(4)（站长之家，NS `v1/v2.dnsip.com`）、`challenge.rivers.chaitin.cn`(1)（长亭科技，NS `f1g1ns*.dnspod.net`）、`foxirj.com`(1)（佛系软件，NS `DNS19/20.HICHINA.COM`）。全部 `oc-cn-domain` 命中且 NS 均指向国内解析商。
  - **`cn.yaml`「Baidu / 百度」组**：`baidu.hk` / `baidupcs.com` / `hao123.com` / `apollo.auto` / `yoojia.com`（5 个）。命中 `baike.baidu.hk`(1)、`bdbl-cm01.baidupcs.com`(1)、`user.hao123.com`(1)、`developer.apollo.auto`(1)、`www.yoojia.com`(1)。依据：`baidu.hk` 判据 1 BRAND-ANCHOR（`baidu.com` 已在 `cn.yaml:88`）；其余四者 DoH NS 均为 `NS1-4.BAIDU.COM` / `dns.baidu.com`（`yoojia.com` 另有 RDAP 注册商 ZDNS 佐证），百度网盘 / 百度导航 / Apollo 自动驾驶 / 有驾均为百度系产品。
  - **`cn.yaml`「抖音 / 头条 CDN 与网页版（2026-12-01 漏网之鱼补录）」新组**：`douyinpic.com` / `douyinstatic.com` / `douyinvod.com` / `huoshanstatic.com` / `pstatp.com` / `iesdouyin.com` / `byteeffecttos.com`（7 个）。命中 `p3-pc-sign.douyinpic.com`(9)+`p26-sign.douyinpic.com`(6)+`p11-sign.douyinpic.com`(3)+`p3-pc.douyinpic.com`(3)+`p9-pc-sign.douyinpic.com`(1)、`lf-douyin-pc-web.douyinstatic.com`(14)+`sf1-cdn-tos.douyinstatic.com`(1)、`v11-weba.douyinvod.com`(9)+`v26-web.douyinvod.com`(1)、`sf1-cdn-tos.huoshanstatic.com`(1)、`s2.pstatp.com`(1)、`www.iesdouyin.com`(1)、`lf3-effectcdn-tos.byteeffecttos.com`(1)+`lf6-effectcdn-tos.byteeffecttos.com`(1)。依据：全部 DoH NS `vip3/vip4.alidns.com`（字节系常规解析），域名语义为抖音图片 / 静态资源 / 点播 / 火山静态 / 今日头条静态 / 抖音 PC 网页版 / 剪映特效 TOS，归 `cn.yaml` 字节系（2026-11-28 七厂商并入后字节国内规则统一在 `cn.yaml`）。
  - **`direct.yaml`「域名查询 / RDAP（2026-12-01 漏网之鱼补录）」新组**：`verisign-grs.com` / `ripe.net` / `registry.co` / `hkirc.hk` / `whois.twnic.net.tw` / `uniregistry.net` / `rrpproxy.net` + `whois.nic.io` / `whois.nic.xyz` / `whois.nic.me` / `whois.nic.name` / `whois.nic.online` / `whois.nic.site` / `whois.nic.us` / `whois.nic.work`（15 条规则）。命中全部为 `whois` / `curl` 进程的注册局与 RIR 端点：`whois.verisign-grs.com`(28) 判据 2 兄弟域（`verisign.com` 已在 `:235`）；`stat.ripe.net`(14)+`rdap.db.ripe.net`(2)+`rest.db.ripe.net`(1) 与 `:307-309` 的 apnic/arin/iana 同组同类；`whois.registry.co`(6) 首页 title 实证为「.CO Domain Registry」；`whois.hkirc.hk`(4) 香港注册局；`whois.twnic.net.tw`(4) TWNIC（主域归并 `net.tw` 属启发式偏差，按实际域落精确 `DOMAIN`）；`whois.uniregistry.net`(4) / `whois.rrpproxy.net`(2) 注册商 whois；`whois.nic.{io,xyz,me,name,online,site,us,work}` 各 TLD 注册局 whois——判据 1 精确主机先例（库内已有 `DOMAIN,rdap.nic.download` / `.me` / `.fit` / `.ms`），故补 `whois.nic.*` 精确主机而非 `nic.io` 主域后缀，避免误覆盖他人 `*.nic.io` 子域。
  - **`direct.yaml`「开源项目 / 开发者资源」**：`f-droid.org`。命中 `f-droid.org`(6)，进程 `curl`。F-Droid 开源 Android 应用仓库，与同组 videolan / ffmpeg / opentelemetry / postgresql 同为海外开源资源站。
  - **`proxy.yaml`「Cloud Server」**：`oraclecloud.com`。命中 `signup-api.oraclecloud.com`(4)，进程 `Mail`。判据 2 同厂商兄弟域 `oracle.com` 已在同组 `:193`。
  - **`proxy.yaml`「海外站点 / 服务（2026-12-01 漏网之鱼补录）」新组**：`substack.com` / `substackcdn.com` / `hostinger.com` / `http.cat` / `catchingnow.com` / `edisoncrackers.com`（6 个）。命中 `chinaunofficialarchives.substack.com`(4)+`substack.com`(1)、`substackcdn.com`(4)（同厂商 CDN，NS awsdns）、`www.hostinger.com`(2)（进程 whois，立陶宛主机商）、`http.cat`(1)（HTTP 状态码猫咪图站，NS Cloudflare）、`icebox.catchingnow.com`(2)（首页 title「Ice Box: freeze Android apps you rarely use」，NS Cloudflare）、`edisoncrackers.com`(1)+`www.edisoncrackers.com`(1)（首页 title 印度 Sivakasi 烟花电商，RDAP Hostinger + NS dns-parking）。均无国内实证（NS 为海外解析），按海外杂项归 `proxy.yaml`。
- 未收录及原因：
  - **`cc.cd`**（skip 模式不归类）：命中 `skeet.cc.cd`(8)，进程 `firefox`。DoH 解析到 Cloudflare IP，首页仅返回 Cloudflare `error code: 1033`（Argo tunnel 无 origin 服务）；`.cd` 后缀无 RDAP 服务（rdap.org 返回 404），无法取得注册商证据。更关键的是 `cc.cd` 是公共免费二级域（`model.uprime.cc.cd` 已在 `direct.yaml:439` 走直连），整段收录会误覆盖他人站点，故按**精确子域 `skeet.cc.cd`** 登记 skip-list，不落盘 yaml。
  - covered 20 主域整批跳过（`hf.space` → proxy.yaml:1242、`iana.org` / `rdap.org` / `verisign.com` / `arin.net` / `ipip.net` / `agnes-ai.com` / `inputsource.pro` / `openrouter.ai` → direct.yaml、`qlogo.cn` / `qpic.cn` / `weixin.com` / `weixinbridge.com` / `servicewechat.com` → wechat.yaml、`jsdelivr.net` → direct.yaml:18、`models.dev` / `usemagpie.ai` / `opencode.ai` → proxy.yaml、`yhgfb-cn-static.com` / `geetest.com` → direct.yaml、`a2z.com` 等）。其中 `wx.qlogo.cn` / `mmbiz.qpic.cn` / `cube.weixinbridge.com` / `shortcloud.weixin.com` / `servicewechat.com` / `lf-douyin-pc-web.douyinstatic.com`（补录前）/ `myip.ipip.net` 为 `oc-cn-domain` 类别，主域多已被既有 `DOMAIN-SUFFIX` 覆盖（规则集先于本地 yaml 匹配，非规则缺失），按 skill 第 7 节整批跳过。
  - 裸 IP `1.1.1.1` / `8.8.8.8` 均已被 `dns.yaml:4/2` 覆盖，无新增。
  - skip-list 命中 2 项（`proigor.com` ×2 / `tronlit.com` ×1）均为历史已裁决无主端点，自动跳过。本轮无广告/追踪类新主域、无伪域名/探针族命中、无 `manual-review` 命中。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` 新增 0）。skip-list 新增 skip 2 行（`cc.cd` + `skeet.cc.cd`，同一裁决的主域说明行与精确子域行）。**AGENTS.md「已裁决结论」清单同步延后**（受保护文件，automation 轮不可写，待交互式会话第 0 节对齐）。
- 自检结果：`find_duplicates.py` 跨文件重复 0 / 文件内重复 0，退出码 0（`DUPLICATES.md` / `duplicates.json` 已同步更新）；`yaml.safe_load` 校验 `cn.yaml`（payload 198）/ `direct.yaml`（316）/ `proxy.yaml`（1127）均通过；补录后 `check_coverage` 复核 14 个抽样主域全部 COVERED，`cc.cd` 按预期仍 UNCOVERED（skip 不落盘）。
- Git：main 提交（`cn.yaml` + `direct.yaml` + `proxy.yaml` + `skip-list.txt` + `changelog.md` + `DUPLICATES.md` + `duplicates.json`）→ push → 校验 `0  0`。

## 2026-11-30 漏网之鱼归类：昨日 11-29 日志 11 主域补录 + 2 无主端点裁决（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-11-29_07-06-25`（昨日日期前缀，`cp -R` 自 `~/.config/clash.meta/logs`，只读源不做 mv/rm；4 个文件：`clashx.log` / `clashx_core_29_07-06-38.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`）。同步准备：`git fetch` 见远程与本地一致，双向 `0  0`（本轮无 bot 新提交）。
- 提取量：候选域名 35 个（`match Match` 22 / `oc-cn-domain` 13），主域归并 33 个；公网裸 IP 0 个；skip-list 命中 2（`plus.hisball.com` ×2 / `techvaso.com` ×2，均 skip 已裁决无主端点）；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定：covered 19 / uncovered 14（brand-anchor 4 条对应 3 主域）。
- 补录明细（11 主域 11 个域名，3 文件）：
  - **`ibkr.com.cn`** → `us-broker.yaml`「盈透」组追加。命中 `www.ibkr.com.cn`(7)，类别 `oc-cn-domain`。判据 1 BRAND-ANCHOR：库内已有 `DOMAIN-SUFFIX,ibkr.com` @ us-broker.yaml:11，标签 `ibkr` 逐字符相同，`.com.cn` TLD 变体零歧义补录。
  - **`amazonaws.com.cn`** → `proxy.yaml`「云服务 / CDN / 证书」组追加。命中 `lb-pspl-rawfile.s3.cn-north-1.amazonaws.com.cn`(2)，类别 `oc-cn-domain`（AWS 中国 S3）。判据 1 BRAND-ANCHOR：库内已有 `DOMAIN-SUFFIX,amazonaws.com` @ proxy.yaml:231，标签 `amazonaws` 逐字符相同，`.com.cn` TLD 变体零歧义补录。
  - **`a2z.com`** → `proxy.yaml`「云服务 / CDN / 证书」组追加。命中 `redirect.prod.experiment.routing.cloudfront.aws.a2z.com`(1)，类别 `mm`，进程 `firefox`。归属依据：子域结构含 `cloudfront.aws`（AWS CloudFront 路由实验端点），`amazonaws.com` 已在同组，AWS 基础设施归代理。
  - **`agnes-ai.cn`** → `direct.yaml`「AI 服务 / 工具」组追加。命中 `api.agnes-ai.cn`(1)，类别 `oc-cn-domain`。判据 1 BRAND-ANCHOR：库内已有 `DOMAIN-SUFFIX,agnes-ai.com` @ direct.yaml:412 + `DOMAIN-SUFFIX,agnes-ai.space` @ direct.yaml:413，标签 `agnes-ai` 逐字符相同，`.cn` TLD 变体零歧义补录。
  - **`media-amazon.com`** → `direct.yaml`「CDN / 证书 / DNS」组追加。命中 `m.media-amazon.com`(8)，类别 `mm`，进程 `firefox`。判据 2 同厂商兄弟域：同组已有 `DOMAIN-SUFFIX,images-amazon.com` @ direct.yaml:122，Amazon 商品图片 CDN，同类基础设施。
  - **`ssl-images-amazon.com`** → `direct.yaml`「CDN / 证书 / DNS」组追加。命中 `images-na.ssl-images-amazon.com`(6) + `images-fe.ssl-images-amazon.com`(1)，类别 `mm`，进程 `firefox`。判据 2 同厂商兄弟域：与 `images-amazon.com` 同为 Amazon SSL 图片 CDN。
  - **`siege-amazon.com`** → `direct.yaml`「CDN / 证书 / DNS」组追加。命中 `static.siege-amazon.com`(1)，类别 `mm`，进程 `firefox`。Amazon 静态资源 CDN（SIEGE = Amazon 静态内容分发网关），判据 2 同厂商兄弟域。
  - **`ke.com`** → `direct.yaml` 新增「贝壳找房 / Beike（2026-11-30 漏网之鱼补录）」组。命中 `sz.ke.com`(1)，类别 `oc-cn-domain`（国内可达），进程 `2.1.332`。归属依据：贝壳找房深圳站，国内房地产平台，AGENTS.md issues-domain 处置规则「agent 判定高度归属国内的域名归 direct.yaml」；不新建厂商文件。
  - **`ameba.jp`** → `proxy.yaml` 新增「海外站点 / 日本互联网服务（2026-11-30 漏网之鱼补录）」组。命中 `stat100.ameba.jp`(1)，类别 `mm`。CyberAgent 旗下日本博客平台 Ameba，海外杂项归代理。
  - **`livedoor.com`** → `proxy.yaml` 同组追加。命中 `blog.livedoor.com`(1)，类别 `mm`。LY Corporation 旗下日本门户网站 Livedoor，海外杂项归代理。
  - **`mbga.jp`** → `proxy.yaml` 同组追加。命中 `ava-a.sp.mbga.jp`(1)，类别 `mm`。DeNA 旗下日本手游平台 Mobage，海外杂项归代理。
- 未收录及原因：
  - **`proigor.com`**（无主端点，skip 模式不归类）：NameCheap 注册 + Cloudflare NS + RDAP 无注册人实体 + A 记录解析至哈萨克斯坦 VPS（ps.kz PSKZ-HOSTING-VPS-ALA）+ 首页为占位页面（`<title>Random Page</title>` + 随机 hex 文本）+ 无进程信息（2 次命中）。同 antpeak/hibchr/zorvian 特征，已同步追加 skip-list（skip 模式），不进 issues-domain.md。
  - **`tronlit.com`**（无主端点，skip 模式不归类）：NameCheap 注册 + Cloudflare NS + RDAP 无注册人实体 + A 记录解析至 Cloudflare IP（172.67.214.105 / 104.21.78.8）+ 首页空响应（HTTP 200 / 0 bytes）+ 无进程信息（1 次命中）。同 antpeak/hibchr/zorvian 特征，已同步追加 skip-list（skip 模式），不进 issues-domain.md。
  - covered 19 主域整批跳过（`hf.space` → proxy.yaml、`openrouter.ai` → direct.yaml、`qlogo.cn` / `weixin.com` / `qpic.cn` / `weixinbridge.com` / `servicewechat.com` / `wechat.com` → wechat.yaml、`sina.com.cn` → cn.yaml、`usemagpie.ai` → proxy.yaml、`eastmoney.com` → direct.yaml、`codebuff.com` → direct.yaml、`models.dev` / `opencode.ai` → proxy.yaml、`agnes-ai.com` → direct.yaml、`freebuff.com` → direct.yaml、`inputsource.pro` → direct.yaml、`postgresql.org` → direct.yaml、`sensenova.cn` → direct.yaml）。其中 `wx.qlogo.cn` / `money.finance.sina.com.cn` / `shortcloud.weixin.com` / `mmbiz.qpic.cn` / `cube.weixinbridge.com` / `www.ibkr.com.cn`（补录前）/ `lb-pspl-rawfile.s3.cn-north-1.amazonaws.com.cn`（补录前）/ `api.agnes-ai.cn`（补录前）/ `sz.ke.com`（补录前）为 `oc-cn-domain` 类别，主域多已被既有 `DOMAIN-SUFFIX` 覆盖（规则集先于本地 yaml 匹配，非规则缺失），按 skill 第 7 节整批跳过。
  - skip-list 命中 2 项（`plus.hisball.com` ×2 / `techvaso.com` ×2）均为历史已裁决无主端点，自动跳过。
  - 本轮无广告/追踪类新主域、无伪域名/探针族命中、无 `manual-review` 命中、无 issues-domain 新增。
- 自检结果：`find_duplicates.py` 报跨文件重复 0 / 文件内重复 0，退出码 0（`DUPLICATES.md` / `duplicates.json` 已同步更新）；`yaml.safe_load` 校验 `us-broker.yaml` / `proxy.yaml` / `direct.yaml` 均通过。
- Git：同步准备 `git fetch` 双向 `0  0`（无 bot 新提交）；提交（`us-broker.yaml` + `proxy.yaml` + `direct.yaml` + `skip-list.txt` + `changelog.md` + `DUPLICATES.md` + `duplicates.json`）→ push → 校验 `0  0`。

## 2026-11-30 telegram.yaml 并入 proxy.yaml：先删 6 条冗余 IP 再合并（用户指令）

- 背景：用户要求先处理 `telegram.yaml` 中被同文件更宽网段完全包住的 6 条 IP 规则，再把处理后的文件并入 `proxy.yaml`，减少一个规则文件，同时保证匹配结果不变。
- 冗余删除（脚本用 `ipaddress` 逐条验证子网包含关系，非字符串匹配）：
  - 5 条 IPv4：原 `telegram.yaml:4` / `:6` / `:7` / `:8` / `:9` 均完整落在原 `:5` 的 /16 内（Telegram 名下大网段），删除后匹配结果不变；
  - 1 条 IPv6：原 `telegram.yaml:54` 的 /48 完整落在原 `:52` 的 /47 内；
  - 删除后复查：剩余 47 条 IP 规则两两之间不再存在包含关系，影子规则 0 条。
- 合并明细：剩余 53 条规则（47 条 IP + 6 条域名后缀）按原顺序追加到 `proxy.yaml` 尾部，新增组头 `# === Telegram（2026-11-30 由 telegram.yaml 并入）===`；`proxy.yaml` 规则数 1062 → 1115。合并前核对：与 `proxy.yaml` 既有规则零 IP 重叠、零域名重复。
- 文件删除：`git rm telegram.yaml`；原文件 59 条规则中 6 条冗余删除、53 条全部转移，无内容丢失。
- 文档同步：README「规则文件」表删 `telegram.yaml` 行，`proxy.yaml` 说明补充 Telegram；`.agents/skills/fill-domains-from-log/SKILL.md` 主题文件示例 `telegram.yaml` → `youtube.yaml`；`AGENTS.md` 无 `telegram.yaml` 引用，无需改动。
- 未处理：本地未跟踪 `config.yaml` 运行副本仍保留 `telegram` rule-provider 与「电报」策略组；该文件只是运行配置副本，改它不影响正在运行的 ClashX Meta。运行配置需手动删除 telegram provider、「电报」组和 `RULE-SET,telegram,电报` 行后，Telegram 才会随 `RULE-SET,proxy,PROXY` 走 PROXY 组。
- 自检结果：合并后、删除 `telegram.yaml` 前，`find_duplicates` 曾报 53 条跨文件重复（同一份规则同时存在于两文件，属预期中间态）；`git rm telegram.yaml` 后重跑为跨文件 0 / 文件内 0，退出码 0，`DUPLICATES.md` / `duplicates.json` 已同步更新。`proxy.yaml` `yaml.safe_load` 通过，Telegram 组 53 条、组内影子规则 0。
- Git：同步准备 `git fetch` 见远程 `978b80c`（bot 的 reject.yaml 自动合并）→ `pull --rebase` 快进 → 双向 `0 0`；main 提交（`proxy.yaml` + README + SKILL + changelog + 报告 + `telegram.yaml` 删除）→ push → 校验 `0 0`。

## 2026-11-29 漏网之鱼归类：昨日 11-28 日志 5 主域补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-11-28_11-12-38`（昨日日期前缀，`cp -R` 自 `~/.config/clash.meta/logs`，只读源不做 mv/rm；4 个文件：`clashx.log` / `clashx_core_28_11-12-49.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`）。同步准备：`git fetch` 见远程 `e41812d..c9c4606`（bot 的 reject.yaml 自动合并），`pull --rebase` 快进后双向 `0  0`。
- 提取量：候选域名 28 个（`match Match` 21 / `oc-cn-domain` 7），主域归并 23 个；公网裸 IP 2 个（`1.1.1.1` / `8.8.8.8`）；skip-list 命中 0（`# skipped` 空）；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 首轮判定：covered 20 / uncovered 5（brand-anchor 3，均为 `nic.me` 的 `rdap.nic.*` 兄弟域）。
- 补录明细（4 主域 5 个域名，2 文件）：
  - **`sina.com.cn`** → `cn.yaml` 新增「新浪 / Sina（2026-11-28 漏网之鱼补录）」组。命中 `money.finance.sina.com.cn`(22)，进程 `Python`，类别 `oc-cn-domain`（命中即国内直连）。归属依据：AGENTS.md「.cn 域名归国内直连侧」+ 2026-10-28 `.cn` 拆分口径（`.cn` 规则已从 `direct.yaml` 拆入 `cn.yaml`）+ 新浪财经为国内站点；`sinaimg.cn`（新浪图床）已在 `cn.yaml:51`，本轮为同厂商主站补齐。同库无其他文件含 `sina.com.cn` 子域规则，无主域宽覆盖冲突。
  - **`codebuff.com` + `freebuff.com`** → `direct.yaml`「AI 服务 / 工具（原 direct-ai.yaml 并入，2026-11-22）」组追加。命中 `www.codebuff.com`(36) / `codebuff.com`(4) / `freebuff.com`(12)，进程 `freebuff` / `node`；`www.codebuff.com` 页面标题为「Freebuff: The free coding agent」（同一产品线）。归属依据：本机 `curl --noproxy '*'` 直连探测 `codebuff.com` 301→`www.` 200 / 0.57s、`freebuff.com` 200 / 1.59s，属可稳定直连杂项 → `direct.yaml`（同 `inputsource.pro` 的直连探测先例）。
  - **`postgresql.org`** → `direct.yaml`「开源项目 / 开发者资源（2026-11-25 漏网之鱼补录）」组追加。命中 `www.postgresql.org`(12)，进程 `2.1.332`。归属依据：PostgreSQL 官方文档站，与同组 go-licenses / opencode 拉取 license、module 元数据性质相同；本机直连探测 200 / 1.67s。
  - **`rdap.nic.me`** → `direct.yaml` 新增「域名查询 / RDAP（2026-11-28 漏网之鱼补录）」组，规则 `DOMAIN,rdap.nic.me`（精确主机）。命中 `rdap.nic.me`(1)，进程 `curl`。归属依据：判据 1——库内已有 `DOMAIN,rdap.nic.download` / `rdap.nic.fit` / `rdap.nic.ms`（`.me` 注册局 Identity Digital 的 RDAP 端点），品牌标签 `nic` 逐字符相同，零歧义补录；与 `.me` 主域无关，故不加 `nic.me` 后缀规则（会误覆盖他人 `*.nic.me`）。
- 未收录及原因：
  - covered 20 主域整批跳过（`hf.space` → proxy.yaml:1240、`usemagpie.ai` → proxy.yaml:1282、`openrouter.ai` → direct.yaml:410、`qlogo.cn` / `qpic.cn` / `weixin.com` / `wechatpay.cn` → wechat.yaml:10/11/4/15、`eastmoney.com` → direct.yaml:351、`jsdelivr.net` → direct.yaml:18、`estk.me` → proxy.yaml:1212、`workbuddy.ai` → cn-global.yaml:22、`models.dev` → proxy.yaml:1223、`inputsource.pro` → direct.yaml:437、`rdap.org` / `identitydigital.services` → direct.yaml:226/227、`tavily.com` → proxy.yaml:1245、`opencode.ai` → proxy.yaml:1217、`agnes-ai.com` → direct.yaml:408）。其中 `wx.qlogo.cn` / `shortcloud.weixin.com` / `mmbiz.qpic.cn` / `www.workbuddy.ai` / `money.finance.sina.com.cn`(补录前) / `gtimg.wechatpay.cn` 为 `oc-cn-domain` 类别，主域多已被既有 `DOMAIN-SUFFIX` 覆盖（规则集先于本地 yaml 匹配，非规则缺失），按 skill 第 7 节整批跳过。
  - 裸 IP `1.1.1.1` / `8.8.8.8` 均已被 `dns.yaml:4/2` 覆盖，无新增。
  - 本轮无广告/追踪类新主域、无伪域名/探针族命中、无 `manual-review` 命中。
- 待人工确认：无新增（`issues-domain.md` 维持 0 项，skip-list `manual` 新增 0，skip-list 无新增/移除项）。
- 自检结果：`find_duplicates` 跨文件重复 0、intra-file 重复 0，退出码 0（历史基线 `settings.crashlytics.com` 与 `config.yaml` 噪声均已不在报告内）；`direct.yaml` / `cn.yaml` `yaml.safe_load` 通过（pyyaml 解释器）；补录后 `check_coverage` 复核 `codebuff.com` / `freebuff.com` / `postgresql.org` / `sina.com.cn` 均 COVERED，`rdap.nic.me` 按预期仍显示 UNCOVERED（输入为 `.me` 主域，实测规则为精确主机，与既有 `rdap.nic.download` 同形态）。
- Git：main 提交 → push → 校验 `0  0`。

## 2026-11-28 skill 活文档同步：修正 11-28 两轮整合遗留的已删文件失效引用

- 背景：2026-11-28 两轮规则文件整合（7 国内厂商 + proxy-ai → `cn.yaml` / `proxy.yaml`；line / fin-media → `social.yaml`、nvidia → `proxy.yaml`、hk-broker → `hk-bank` 改名 `hk.yaml`）后，skill 活文档与脚本示例仍指向已删文件。只修「活文档 / 活示例」（下一轮 Agent 会照抄执行的部分），历史记录（memory 日志、`trigger_eval.py` 回归夹具、skip-list 注释、AGENTS.md 判据 5/166 行历史叙述）保持原样。
- 修正明细：
  - `verify_landing.py` docstring + `verify-landing/README.md` 示例：`--yaml bytedance.yaml proxy.yaml` → `--yaml cn.yaml proxy.yaml`；示例域改与参数自洽组合 `applogcdn.com`(现 `cn.yaml`) / `pixpix.com`(现 `proxy.yaml`) / `sitemana.com`(skip 项)；
  - `fill-issues-domain/references/evidence-collection.md` 两行实测表：`bytedance.yaml` → 标注「2026-11-28 起归 `cn.yaml`」；`proxy-ai.yaml` → 标注「2026-11-28 起归 `proxy.yaml`」；
  - `AGENTS.md` 命名规则示例：`hk-broker.yaml` / `fin-media.yaml`（已删）→ `us-broker.yaml` / `fin-tech.yaml`（现存）；
  - `hk.yaml` 删空组头「# === 香港银行 ===」（组下 0 规则，银行规则实际挂在 ZA Group / 汇立 / 传统银行等组头下）。
- 验证：`verify_landing.py` `py_compile` 通过；`trigger_eval.py` 离线回归失败 0 条（夹具未动）；全库空组头扫描 0；`find_duplicates` 跨文件 0 / 文件内 0 退出码 0；活文档失效引用扫描清零（含 `fill-domains-from-log` 第 7 节路由表与判据 6，已于 11-28 两轮内同步过）。
- 并发注记：本条目提交时 `proxy.yaml`（estk.me）/ `direct.yaml`（inputsource.pro）为在途自动化轮改动，未纳入本次暂存；顶部「漏网之鱼归类 11-27」条目随本文件一并入库，其 Git 操作链由该轮补全。
- Git：main 提交（skill 活文档 4 + hk.yaml + AGENTS.md + changelog；`duplicates.json` 因含在途改动不纳入，留待下轮）→ push → 校验 `0 0`。

## 2026-11-28 漏网之鱼归类：昨日 11-27 日志 2 主域补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-11-27_06-06-46`（昨日日期前缀，`cp -R` 自 `~/.config/clash.meta/logs`，只读源不做 mv/rm；4 个文件：`clashx.log` / `clashx_core_27_06-06-57.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`）。仓库 `log/clashx-meta-log/` 本轮为空，无上轮遗留；`diff -rq` 与源目录一致（cp 快照）。
- 提取量：候选域名 15 个（`match Match` 14 / `oc-cn-domain` 1），主域归并 11 个；公网裸 IP 0；skip-list 命中 0（`# skipped` 空）；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 首轮判定：covered 9 / uncovered 2（brand-anchor 0）。
- 补录明细（2 主域，2 文件）：
  - **`estk.me`** → `proxy.yaml` 新增「漏网之鱼（2026-11-28 补录）海外服务 / 工具」组。命中 `www.estk.me`(2) / `store.estk.me`(2) / `api.estk.me`(6)，均 firefox、均落 `漏网之鱼[🇯🇵日本2S2]`。归属依据：ESTKme Technology Limited 可插拔 eSIM 卡厂商（`store.estk.me/manual` 页面标题「ESTKme Technology Limited – Turnkey LPAe solution」、App Store「ESTKme」、第三方评测文可证），域名无国内主体实证（NS 为 Cloudflare `bristol`/`junade`，RDAP 无注册商实体返回）；首页与 api 直连、走代理均 403 challenge（Cloudflare 挑战页），跨域访问需代理更稳，按 AGENTS.md「海外杂项归 `proxy.yaml`」+ 2026-10-28 裁定处理。
  - **`inputsource.pro`** → `direct.yaml` 新增「macOS 工具（2026-11-28 漏网之鱼补录）」组。命中 `inputsource.pro`(1)，进程 `Input Source Pro`（进程名与产品同名，开源 Mac 输入法自动切换工具 `runjuu/InputSourcePro`）。归属依据：本机 `curl --noproxy '*'` 直连探测 HTTP 200 / 0.85s，属可稳定直连杂项 → `direct.yaml`。
- 未收录及原因：
  - covered 9 主域整批跳过（`hf.space` → proxy.yaml:1235、`openrouter.ai` → direct.yaml:410、`workbuddy.ai` → cn-global.yaml:22、`usemagpie.ai` → proxy.yaml:1277、`tavily.com` → proxy.yaml:1240、`models.dev` → proxy.yaml:1218、`opencode.ai` → proxy.yaml:1212、`agnes-ai.com` → direct.yaml:408、`vercel-status.com` → proxy.yaml:203）；其中 `www.workbuddy.ai` 为 `oc-cn-domain` 类别，主域已被 `cn-global.yaml` 的 `DOMAIN-SUFFIX,workbuddy.ai` 覆盖（规则集先于本地 yaml 匹配，非规则缺失）。
  - 本轮无裸 IP、无广告/追踪类新主域、无伪域名/探针族命中。
- 待人工确认：无新增；`issues-domain.md` 维持 0 项，skip-list `manual` 新增 0。
- 备注（日志缺口，非本轮遗漏）：源目录 `~/.config/clash.meta/logs` 下 `2026-11-25_11-06-01` / `2026-11-26_10-11-48` 两日日志仍未经处理（changelog 最近一轮归类条目为 2026-11-25，处理的是 11-24 日志），按「只处理昨天」纪律本轮不纳入，留待用户决定是否补跑。
- 自检结果：`find_duplicates` 跨文件重复 0、intra-file 重复 0，退出码 0（历史基线 `settings.crashlytics.com`、`config.yaml` 噪声均已不在报告内）；`proxy.yaml` / `direct.yaml` `yaml.safe_load` 通过；新增 2 主域 `check_coverage` 复核 covered 2 / uncovered 0。
- Git：main 提交 → push → 同步 `0 0`。

## 2026-11-28 IP 风控优化：影子规则瘦身 42 条 + AI 推理平台风控白名单 8 域预置

- 影子规则瘦身（同文件内「主域 SUFFIX + 其子域」双写，功能完全重复，逐条脚本比对定位后删除）：`us-payment.yaml` 13 条（paypal 9 子域 + wise 3 子域，保留主域 `paypal.com` / `wise.com`）、`proxy.yaml` 10 条（`ai.io.net`/`status.io.net` 被 `io.net` 覆盖等）、`cn.yaml` 4 条（`weixin.qq.com` 被 `qq.com` 覆盖、`lightai/time1.cloud.tencent.com` 被 `cloud.tencent.com` 覆盖、`apiintl.biliapi.net` 被 `biliapi.net` 覆盖）、`google.yaml` 4 条（`api.osv.dev` 等）、`hk.yaml` / `apple.yaml` / `cn-global.yaml` / `telegram.yaml` / `us-broker.yaml` 各 1 条；共 42 行（含 2 个变空组头「WeChat / 微信」「Antigravity」及其在 `google.yaml` 头部 TOC 的 `# 4. Antigravity` 行，TOC 重编号 5→4）。删除后全库 13 个受影响文件 `yaml.safe_load` 通过，`find_duplicates` 0 重复。
- `proxy.yaml` AI 段清理：删死组头「MiniMax 国际版」（组下 0 规则，`minimax.io` 实际在 `direct.yaml:413` 可直连侧）；`hf.space` / `hf.co` 孤儿规则补「Hugging Face」组头。
- AI 风控白名单预置（不依赖日志命中，用户 2026-11-28 裁定）：`groq.com` / `cohere.com` / `together.ai` / `replicate.com` / `fal.ai` / `baseten.co` / `elevenlabs.io` / `deepmind.com` 8 域 → `proxy.yaml` 新增「AI 推理平台（2026-11-28 风控预置白名单）」组；`google.ai` → `google.yaml`「Google 核心域名」组（判据 1 BRAND-ANCHOR `google` @ google.yaml:19）。此前 9 域 `check_coverage` 全部 UNCOVERED，访问会落 `MATCH` 兜底而非 AI 风控节点。
- 自检：全库空组头扫描 0、影子残留扫描 0、`find_duplicates` 0 重复退出码 0、全部 yaml `yaml.safe_load` 通过。
- Git：main 提交（13 改）→ push → 校验 `0 0`。

## 2026-11-28 规则文件整合（二）：line / fin-media 并入 social.yaml、nvidia 并入 proxy.yaml、hk-broker 并入 hk-bank 并改名 hk.yaml

- 用户指令整合：`line.yaml` + `fin-media.yaml` → `social.yaml`（`git rm` 两源文件）；`nvidia.yaml` → `proxy.yaml`（`git rm`）；`hk-broker.yaml` → `hk-bank.yaml` 后 `git mv hk-bank.yaml hk.yaml`（`git rm` hk-broker.yaml）。
- 合并前查重：5 个源文件全部规则与全库其余业务 yaml 及彼此零交集（逐条脚本比对），无需去重。
- 结果：`social.yaml` payload 9 → 44 规则（LINE 21 / 财经媒体 14 并入）；`proxy.yaml` payload 1060 → 1063 规则（新增 NVIDIA 3 条）；`hk.yaml`（原 hk-bank.yaml）39 规则 = 银行 27 + 券商 12（长桥 / uSMART 组）。
- 文档同步：README 规则表删 5 行（fin-media / hk-bank / hk-broker / line / nvidia），新增 `hk.yaml` 行（香港银行与港股券商），`social.yaml` / `proxy.yaml` 说明更新；AGENTS.md 判据 6 `hk-bank` → `hk.yaml`；`fill-domains-from-log/SKILL.md` 示例引用 `hk-bank.yaml` → `hk.yaml`。
- 自检：`find_duplicates` 跨文件 0、文件内 0，退出码 0；`social.yaml` / `proxy.yaml` / `hk.yaml` `yaml.safe_load` 通过（pyyaml 解释器）。
- Git：main 提交（4 删 + 1 改名 + 3 改 + 文档）→ push → 校验 `0 0`。

## 2026-11-28 规则文件整合：7 国内厂商文件并入 cn.yaml、proxy-ai.yaml 并入 proxy.yaml

- 用户指令整合：`baidu.yaml` / `bilibili.yaml` / `bytedance.yaml` / `alibaba.yaml` / `netease-music.yaml` / `tencent.yaml` / `xhs.yaml` 共 7 文件并入 `cn.yaml`（`git rm` 删除源文件，保留原分组注释头并归一至 0 列）；`proxy-ai.yaml` 并入 `proxy.yaml` 尾部（`git rm` 删除）。
- 合并前查重：8 个源文件全部规则（cn 侧 127 条 / proxy-ai 侧 43 条）与全库其余业务 yaml 及源文件间零交集（逐条脚本比对），无需去重。
- 结果：`cn.yaml` 规则数 52 → 179（逐段累计 56/72/104/121/148/177/179），新增「网易云音乐」组头（原文件头部规则无组头）；`proxy.yaml` payload 规则数 1017 → 1060（并入 43 条）。两文件头注说明已更新。
- 文档同步：README「规则文件」表删 8 行、`cn.yaml` / `proxy.yaml` 行说明并入；AGENTS.md「文件分类规则」四条更新（国内厂商归 `cn.yaml`、AI 需代理归 `proxy.yaml`、-global 三对已于 2026-11-22 并入 `cn-global.yaml`）；`fill-domains-from-log/SKILL.md` 第 7 节路由表同步（`fill-issues-domain` 的 `trigger_eval.py` 回归夹具为 2026-10-28 历史记录含已删 `bytedance-global.yaml`，不动）。
- 未处理：本地未跟踪 `config.yaml` 运行副本内仍引用 `heximao/rule_provider/{alibaba,bytedance,proxy-ai}.yaml` CDN 旧地址（另一仓库 rule_provider 的产物，本次不改；用户如需可后续在 rule_provider 仓库同步）。
- 自检：`find_duplicates` 跨文件 0、文件内 0，退出码 0；`cn.yaml` / `proxy.yaml` `yaml.safe_load` 通过（pyyaml 解释器）。
- Git：main 提交（8 删 + cn/proxy 改 + README / AGENTS / SKILL / changelog / 报告）→ push → 校验 `0 0`。

## 2026-11-28 find_duplicates 脚本：排除 config.yaml 本地配置副本

- 修改 `scripts/find-duplicates/find_duplicates.py`：`EXCLUDED` 集合由 `{'reject.yaml'}` 扩展为 `{'reject.yaml', 'config.yaml'}`。`config.yaml` 是未跟踪的 ClashX Meta 运行配置副本，脚本此前将其 `-` 列表行（策略组名、DNS 配置值、端口等）误报为文件内重复（23 条噪声），导致退出码恒为 1，无法作为门禁。
- 重跑脚本验证：扫描 39 个 yaml（`reject.yaml` / `config.yaml` 均跳过），跨文件重复 0、文件内重复 0，退出码 0。顺带确认 AGENTS.md 记载的「基线 1 条」（`settings.crashlytics.com` direct/google）已不存在——该规则现仅存于 `google.yaml:75,150,152`，当前全库零重复。
- 重新生成 `scripts/find-duplicates/DUPLICATES.md` 与 `duplicates.json`（随本次提交入库）。
- Git：main 提交 → push → 校验 `0 0`。

## 2026-11-25 漏网之鱼归类：昨日 11-24 双日志 20 域名补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-11-24_09-57-33` 与 `log/clashx-meta-log/2026-11-24_19-36-44`（均为昨日日期前缀，`cp -R` 自 `~/.config/clash.meta/logs`，只读源不做 mv/rm；各 4 个文件：`clashx.log` / `clashx_core_24_*.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，共 8 个）。两文件夹为同一日两次 ClashX 启动产生的 core，无重叠。
- 提取量：候选域名 86 个（`match Match` 83 / `oc-cn-domain` 3），主域归并 62 个；公网裸 IP 3（`1.1.1.1`、`8.8.8.8`、`52.22.50.55`）；skip-list 命中 6（`sg.mmstat.com` 12、`etahub.com` 10、`usercentrics.eu` ×3 子域 9/8/1、`www.clarity.ms` 1）；manual 命中 0；伪域名 4、探针 0、私有 IP 0。
- `check_coverage` 首轮判定：域名 covered 20 / uncovered 41（brand-anchor 2）；IP covered 2 / uncovered 1。
- 补录明细（20 域名，4 个文件）：
  - **`gopkg.in` / `k8s.io` / `yaml.in` / `dario.cat` / `opentelemetry.io` / `ffmpeg.org` / `videolan.org` / `mpg123.de`** → `direct.yaml` 新增「开源项目 / 开发者资源（2026-11-25 漏网之鱼补录）」组（进程 `go-licenses` / `curl` 拉取 license 与 module 元数据，均为开源项目/文档站；本机 `curl --noproxy '*'` 直连探测 200/301/307，判为可稳定直连）。
  - **`ipsw.me`** → 同上组（`api.ipsw.me` 16 次，iOS 固件信息站，curl；直连探测 200）。
  - **`airbnb.cn`** → `direct.yaml` 新增「Airbnb 中国站（2026-11-25 漏网之鱼补录）」组（命中 `airbnb.cn` + `f02aa.airbnb.cn` 且类别为 `oc-cn-domain`＝国内可达；`.cn` 域名归 direct.yaml，2026-10-22 用户裁定）。
  - **`frankfurter.dev`** → `proxy.yaml`「漏网之鱼（2026-11-05 补录）海外杂项」组 `frankfurter.app` 旁（判据 1 BRAND-ANCHOR：标签 `frankfurter` 逐字符相同；ECB 汇率 API 的 TLD 变体，零歧义）。
  - **`arkoselabs.com`** → `proxy.yaml`「机器人验证」组 `hcaptcha.com` 后（BRAND-ANCHOR `openai-api.arkoselabs.com` @ openai.yaml:15；命中 `airbnb-api.arkoselabs.com`＝Airbnb 登录用 Arkose Labs 反 bot 验证，服务需代理加载）。
  - **`airbnb.com` / `muscache.com`** → `proxy.yaml` 新增「漏网之鱼（2026-11-25 补录）海外服务 / 工具」组（Airbnb 主站 + 图片 CDN，firefox；无 `airbnb.yaml`，按 2026-10-28 裁定不新建厂商文件、海外知名公司杂项归 proxy.yaml）。
  - **`browser-intake-us3-datadoghq.com`** → 同上组（判据 2 同厂商兄弟域：`browser-intake-datadoghq.com` @ proxy.yaml:41、`datadoghq.com` @ proxy.yaml:40；注意 `-us3` 非子域拼接，既有后缀规则不覆盖，首轮 check_coverage 亦判 UNCOVERED）。
  - **`bookra1n.com` / `pablostanley.com` / `keydesign.xyz`** → 同上组（各 1 次、无进程名/单 firefox 命中、无产品指向的海外站：BR Team 主页、设计师个人站、Sierra WordPress 主题演示站；直连状态不确定，按兜底规则海外杂项归 proxy.yaml）。
  - **`finnhub.io` / `stooq.com`** → `fin-media.yaml` 新增「财经数据 API（2026-11-25 漏网之鱼补录）」组（finnhub 海外行情数据 API，node 24 次；stooq 历史行情 CSV，curl 2 次；与「财经媒体与数据」文件性质一致）。
- 未收录及原因：
  - **广告/追踪类整批不落盘 21 个主域**（只记录不判断，禁止核对 reject.yaml）：`hubspot.com` / `hsforms.com` / `hsforms.net` / `hscollectedforms.net` / `hs-analytics.net` / `hs-banner.com` / `hs-scripts.com` / `hsadspixel.net` / `hubapi.com`（HubSpot 营销追踪族）、`zoominfo.com` / `zi-scripts.com`（ZoomInfo 访客识别）、`clearbit.com` / `clearbitjs.com` / `clearbitscripts.com`（Clearbit B2B 追踪）、`company-target.com` / `demandbase.com`（Demandbase ABM 广告）、`ketchcdn.com` / `ketchjs.com`（Ketch CMP，先例 usercentrics.eu）、`ninetailed.co`（个性化/实验体验）、`mountain.com`（MNTN 联网电视效果广告平台，首页标题实证）、`pdst.fm`（播客广告追踪前缀）。均已同步写入 skip-list（`skip` 模式），避免下轮重复列表。
  - **裸 IP `52.22.50.55`**（AWS us-east-1，firefox 1 次）：判据 7 要求同厂商 IP 分组已存在，库内无 AWS 网段分组，单次命中无产品指向 → 不归类。
  - covered 20 主域整批跳过（`hf.space` / `phncdn.com` / `openrouter.ai` / `jsdelivr.net` / `tavily.com` / `workbuddy.ai` / `usemagpie.ai` / `rust-lang.org` / `pornhub.com` / `pscp.tv` / `rdap.org` / `verisign.com` / `agnes-ai.com` / `models.dev` / `opencode.ai` / `pusher.com` / `identitydigital.services` / `vercel-status.com` / `metaaiusercontent.com` / `radix.host`）；IP covered 2（`1.1.1.1` → dns.yaml:4、`8.8.8.8` → dns.yaml:2 + google.yaml:27）。
- 待人工确认：无新增，`issues-domain.md` 维持 0 项；skip-list `manual` 新增 0。
- 自检结果：`find_duplicates` 跨文件重复 **0**（历史基线 `settings.crashlytics.com` 已不在报告内）；intra-file 23 条全部为未跟踪 `config.yaml` 的策略组名/DNS 配置值噪声（历史基线，非规则重复），本次新引入 0。被编辑 3 个规则文件（`direct.yaml` / `proxy.yaml` / `fin-media.yaml`）`yaml.safe_load` 全部通过。新增 20 域名 `check_coverage` 复核 covered 20 / uncovered 0。
- Git：main 提交 → push → 同步 `0 0`（本轮新增 skip-list 项 21 条，AGENTS.md「已裁决结论」清单同步延后至交互式会话）。

## 2026-11-24 漏网之鱼归类：昨日 11-23 日志 11 域名补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-11-23_09-59-13`（`cp -R` 自 `~/.config/clash.meta/logs`，只读源；共 4 个日志文件：`clashx.log` / `clashx_core_23_09-59-23.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，均为昨日文件夹内容，无跨日常量）。
- 提取量：候选域名 25 个（`match Match` 25 / `oc-cn-domain` 0），主域归并 21 个；公网裸 IP 2（`1.1.1.1`、`8.8.8.8`，DNS）；skip-list 命中 4（`sg.mmstat.com` 15 次、`usercentrics.eu` ×3 子域各 2 次 = 广告/追踪类，整批不落盘）；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定：域名 covered 10 / uncovered 11（brand-anchor 4）；IP covered 2 / uncovered 0。
- 补录明细（11 域名，共 6 个文件）：
  - **`manus.im`** → `proxy-ai.yaml`「漏网之鱼（2026-09-29 补录）AI 服务」组（判据 1 BRAND-ANCHOR：`manus.space` @ proxy-ai.yaml:50，标签 `manus` 逐字符相同；命中 `manus.im`(4)，curl；Manus AI 主域 TLD 变体，零歧义）。
  - **`factory.com`** → `proxy-ai.yaml`「漏网之鱼（2026-11-05 补录）AI 服务」组（判据 1 BRAND-ANCHOR：`factory.ai` @ proxy-ai.yaml:67，标签 `factory` 逐字符相同；命中 `factory.com`(2)，curl；Factory AI 编程智能体 TLD 变体，零歧义）。
  - **`nekuda.ai`** → `proxy-ai.yaml` 新增「漏网之鱼（2026-11-23 补录）AI 服务」组（RDAP GoDaddy + Cloudflare NS，DoH `104.26.0.85`/`104.26.1.85`/`172.67.75.7`；Nekuda AI 消费者洞察分析服务，海外 AI，进程 curl；AGENTS.md 2026-10-28 兜底：无国内实证的海外 AI 服务归 proxy-ai.yaml）。
  - **`vercel.sh`** → `proxy.yaml`「免费版」组 vercel.com 旁（判据 1 BRAND-ANCHOR：`vercel.com` @ proxy.yaml:202 / `vercel.app` @ proxy.yaml:24，标签 `vercel` 逐字符相同；命中 `api-frameworks.vercel.sh`(2)，firefox；Vercel 函数运行时域，零歧义）。
  - **`vercel-status.com`** → `proxy.yaml`「免费版」组 vercel.com 旁（判据 2 同厂商兄弟域 + 文件内既有 vercel 组；RDAP Amazon Registrar + AWS NS，DoH CNAME `www.vercel-status.com` → `lvglq8h0mdyh.stspg-customer.com` = Atlassian Statuspage 托管；域名语义 = Vercel 状态页；命中 `www.vercel-status.com`(6)，firefox）。
  - **`pusher.com`** → `proxy.yaml` 新增「漏网之鱼（2026-11-23 补录）海外服务 / 工具」组（RDAP MarkMonitor + AWS NS，DoH `ws-us3.pusher.com` → AWS `44.224.4.86` 等；Pusher 实时消息 / WebSocket SaaS 平台，海外；命中 `ws-us3.pusher.com`(4) + `sockjs-us3.pusher.com`(2)，firefox；AGENTS.md 2026-10-28 兜底：海外杂项归 proxy.yaml）。
  - **`ccxt.com`** → 同上组（RDAP Cloudflare Registrar + Cloudflare NS，DoH A = `185.199.108-111.153` 即 GitHub Pages；CCXT 开源加密货币交易库文档站，海外开源工具；命中 `ccxt.com`(1)，firefox；海外杂项归 proxy.yaml）。
  - **`metaaiusercontent.com`** → `meta.yaml`「Meta」组 metaaivm.com 后（RDAP NS = `A/B/C/D.NS.FACEBOOK.COM`、CNAME `htmlpreview.s.metaaiusercontent.com` → `star.c10r.facebook.com` → `57.144.202.141`（Facebook Edge），零歧义 Meta AI 基础设施域；判据 2 同厂商兄弟域，与 2026-11-19 metaaivm.com 同类；命中 `htmlpreview.s.metaaiusercontent.com`(2)，firefox）。
  - **`cloud.run`** → `google.yaml`「Google Cloud Run」组 run.app 旁（RDAP MarkMonitor + NS `ns1-4.google.com`，DoH A = `142.251.210.142`（Google IP 段），零歧义 Google Cloud Run 域；同组已有 `run.app`，Cloud Run 另一官方域；命中 `n2n5o3nlb661.cloud.run`(1)，firefox）。
  - **`radix.host`** → `direct.yaml`「域名查询 / RDAP（2026-09-30 漏网之鱼补录）」组（RDAP Radix Technologies Inc. + NS `ns02.trs-dns.com/net`，`rdap.radix.host` 是 Radix 注册局 RDAP 服务器（CNAME → `rdap-aws.radix.host` → `aws.radix.host` → `64.99.87.24`），进程 curl = agent 自用查询端点；AGENTS.md：Agent 自用查询端点（rdap.org / verisign.com / crt.sh 等）→ direct.yaml「域名查询 / RDAP」组；命中 `rdap.radix.host`(4)，curl）。
  - **`squarecdn.com`** → `us-payment.yaml` 新增「Square / Block（2026-11-23 漏网之鱼补录）」组（RDAP MarkMonitor + AWS NS，DoH `cash-f.squarecdn.com`（命中子域）A = `76.223.91.57`/`13.248.205.93`（AWS Global Accelerator）；Square/Block Inc.（NYSE: XYZ）美股支付公司 CDN，`cash-f` = Cash App；判据「同文件同类分组」——us-payment.yaml 为美股支付公司集合（PayPal/Wise），Square 同类；命中 `cash-f.squarecdn.com`(1)，AgnesCode Helper）。
- 未收录及原因：covered 10 主域整批跳过 —— `rdap.org`（direct.yaml:226）、`verisign.com`（direct.yaml:231）、`jsdelivr.net`（direct.yaml:18）、`identitydigital.services`（direct.yaml:227）、`usemagpie.ai`（proxy-ai.yaml:71）、`agnes-ai.space`（direct.yaml:408）、`hf.space`（proxy-ai.yaml:29）、`arin.net`（direct.yaml:304）、`growingio.com`（direct.yaml:330）、`models.dev`（proxy-ai.yaml:12）；IP covered 2（`1.1.1.1` → dns.yaml:4 + proxy.yaml:82，`8.8.8.8` → dns.yaml:2 + google.yaml:27）整批跳过。
- 整批跳过（skip-list 4 项）：`sg.mmstat.com`(15 — 友盟+ 统计)、`aggregator.service.usercentrics.eu` / `api.usercentrics.eu` / `app.usercentrics.eu` 各 2 次（GDPR CMP 广告/追踪类）。
- 待人工确认：无新增，`issues-domain.md` 维持 0 项。
- 自检结果：`find_duplicates` 跨文件重复 **0**；intra-file 23 条全部为未跟踪 `config.yaml` 的策略组名/DNS 配置值噪声（历史基线，非规则重复），本次新引入 0。被编辑 6 个文件（`proxy-ai.yaml` / `meta.yaml` / `google.yaml` / `direct.yaml` / `us-payment.yaml` / `proxy.yaml`）`yaml.safe_load` 全部通过。新增 11 域名 `check_coverage` 复核 covered 11 / uncovered 0。
- Git：main 提交 → push → 同步 `0 0`（AGENTS.md 同步延后：本轮无新增 skip-list 项，无需同步）。

## 2026-11-22 流媒体规则整合：pornhub.yaml / spotify.yaml 并入 streaming.yaml（交互轮）

- 数据来源：非日志轮，为规则库结构整理。对象为 `pornhub.yaml`（12 规则，成人视频）、`spotify.yaml`（30 规则，含 Spotify 全部域名 + PROCESS-NAME + 2 个 IP-CIDR）、`streaming.yaml`（13 规则，华视影院 / netflix / Twitch / Crunchyroll）。
- 操作与用户指示：「将 pornhub.yaml spotify.yaml 整合入 streaming.yaml」。config.yaml 延续上次裁定由用户自理、本文件不改动。
- 执行明细：
  - `streaming.yaml` 追加两组（保留原分组注释语义）：`# === pornhub / 成人内容（原 pornhub.yaml 并入）===`（含 `# === pornhub ===` 与 `# === xvideos ===` 两个子组，共 12 条）+ `# === Spotify（原 spotify.yaml 并入）===`（含 Spotify 登录取向说明注释 4 行、26 个域名、2 个 PROCESS-NAME、2 个 IP-CIDR，共 30 条）。
  - `git rm pornhub.yaml spotify.yaml`。
- 引用清理：
  - `README.md` 规则文件表：删除 `pornhub.yaml` / `spotify.yaml` 两行，`streaming.yaml` 说明由「Netflix、Disney+、HBO 等」改为「流媒体（Netflix、Spotify、Pornhub、Disney+、Twitch 等）」。
  - `AGENTS.md` 判据 2 示例：`pornhub.yaml` 的「主域+同名 CDN」组 → `streaming.yaml` 的「主域+同名 CDN」组（原 `pornhub.yaml`，2026-11-22 并入）。
  - `config.yaml`：**未改动**（用户裁定自理；合并后 pornhub/spotify 的 CDN URL 将 404，用户需自行将 rule-provider 与 RULE-SET 合并指向 `streaming.yaml`，或保留直达策略组）。
- 自检结果：`find_duplicates.py` 跨文件重复 **0**，文件内 23 条为 `config.yaml` 策略组名/DNS 值噪声（历史基线，非规则重复），**本次新引入 0**；`yaml.safe_load` 通过（`streaming.yaml` payload **55** = 原 streaming 13 + pornhub 12 + spotify 30，逐文件 grep 计数核对一致）；14 个代表域名（pornhub/phncdn/xvideos/xvideos-cdn/xvideos.net/spotify/spotifycdn/scdn.co/byspotify/pscdn.co/netflix/crunchyroll/live-video/huavod）经 `check_coverage.py` 复核全部 COVERED（covered 14 / uncovered 0 / brand-anchor 0）。
- Git 操作链：见提交记录。

## 2026-11-22 海外/国际版规则整合：steam.yaml 重命名 cn-global.yaml 并合并三个 -global 文件（交互轮）

- 数据来源：非日志轮，为规则库结构整理。对象为 `steam.yaml`（6 规则，Steam 游戏平台）、`tencent-global.yaml`（5 规则，腾讯海外）、`alibaba-global.yaml`（1 规则，ModelScope 国际版）、`bytedance-global.yaml`（13 规则，字节海外 Trae/TikTok/Lark）。
- 操作与用户指示：「将 steam.yaml 重命名为 cn-global.yaml，将 tencent-global/alibaba-global/bytedance-global 迁入 cn-global.yaml。无需校验域名归属，保证格式正确即可。」用户另行裁定 config.yaml 不改动、由用户自理。
- 执行明细：
  - `git mv steam.yaml cn-global.yaml`（重命名沿用暂存区旧内容，内容修改后需再 `git add` 新路径补上，Git 操作坑见 AGENTS.md）。
  - 合并后 `cn-global.yaml` 共 **25 条规则**，分组头保留原文件厂商语义并标注来源：`# === Steam 商店 / 账户 / API ===` / `# === Steam 社区 / 市场 ===` / `# === Steam 静态资源 / 下载 CDN ===` / `# === 蒸汽平台（Steam 中国）===`（原 steam.yaml）/ `# === Tencent 国际版（原 tencent-global.yaml 并入）===`（含 `# === WorkBuddy AI ===` 与 `# === WorkBuddy / CodeBuddy ===`，原 `tgalileo.com` 组 `# workbuddy ai` 非规范注释头已规范为 `# === Title ===`，域名与 IP-CIDR 原样保留）/ `# === Alibaba 国际版（原 alibaba-global.yaml 并入）===` / `# === ByteDance 国际版（原 bytedance-global.yaml 并入）===`（含 Trae / TikTok / BytePlus / 埋点 APM / Lark / 性能测试平台各子组注释，全部原样保留）。
  - `git rm tencent-global.yaml alibaba-global.yaml bytedance-global.yaml`。
- 引用清理：
  - `README.md` 规则文件表：删除 `alibaba-global` / `bytedance-global` / `steam` / `tencent-global` 四行，新增 `cn-global.yaml` 行（ASCII 序插入 `claude.yaml` 与 `cn.yaml` 之间）。
  - `AGENTS.md` 常见坑：`steam.yaml:3` 空占位引用改写（该空占位为历史遗留，2026-10-17 已随 steam 补录清零，现无业务文件含空占位，仅保留历史说明）。
  - `.agents/skills/fill-domains-from-log/SKILL.md`：归类表「大厂海外/国际版服务」目标文件由 `-global.yaml` 三个文件改为 `cn-global.yaml`；提交信息示例 `trae.ai 归入 bytedance-global.yaml` 改为 `cn-global.yaml`。
  - `config.yaml`：**未改动**（用户裁定自理；合并后三个 global 的 CDN URL 将 404，用户需自行将 rule-provider 与 RULE-SET 指向 `cn-global.yaml`）。
- 自检结果：`find_duplicates.py` 跨文件重复 **0**，文件内 23 条为 `config.yaml` 策略组名/DNS 值噪声（历史基线，非规则重复），**本次新引入 0**；`yaml.safe_load` 通过（`cn-global.yaml` payload **25** = steam 6 + tencent-global 5 + alibaba-global 1 + bytedance-global 13，逐文件 grep 计数核对一致）；21 个代表域名（steampowered/steamcommunity/steamstatic/steamchina/tgalileo/workbuddy/codebuddy/modelscope/trae/traecdn/tiktok/tiktokv/ttwstatic/byteoversea/byteplusapi/bytepluscdn/rtcplus/bytedapm/ibytedapm/larksuite/byte-test）经 `check_coverage.py` 复核全部 COVERED（covered 21 / uncovered 0 / brand-anchor 0）。
- Git 操作链：见提交记录。

## 2026-11-22 AI 规则整合：direct-ai.yaml 并入 direct.yaml 并删除文件（交互轮）

- 数据来源：非日志轮，为规则库结构整理。对象为 `direct-ai.yaml`（17 域名）与 `proxy-ai.yaml`（42 域名）。
- 判据：用户裁定「归属判国内 + 实测佐证」。**实测佐证受本机网络限制无法取得**——本机 Clash 开启 `tun.strict-route` + `dns.dns-hijack: any:53` + `fake-ip`，任何 DNS 路径（`dig @8.8.8.8` / `dig @223.5.5.5` / `--noproxy` 直连 DoH）均返回 fake-ip 掩码 `public-ip-*`，走代理访问 Cloudflare/Google DoH 的响应亦带 `"Comment":"Response from public-ip-*"`，确认远端解析同样被 Clash DNS 模块接管；`ip-api.com` 免费接口拒绝代理 IP。故「直连连通性」维度**无有效数据，不作声称**，归属判定全部改由网页实测证据承担。
- 归属证据（走代理抓取首页 HTML / RDAP / SOA，均为可复核硬证据）：
  - `deepseek.com`：浙ICP备2023025841号，页脚「杭州深度求索人工智能基础技术研究有限公司」。
  - `moonshot.cn`：京ICP备2023011302号-3 + 公网安备11010802043150号，主体「北京月之暗面科技股份有限公司」。
  - `sensecore.cn`：沪ICP备2021035992号，商汤。
  - `sensenova.cn`：页脚「上海商汤智能科技有限公司」。
  - `sensecoreapi.cn`：无网页内容，SOA 为 `vip3.alidns.com. hostmaster.hichina.com.`（阿里云 DNS + 万网注册），且为 `sensecore.cn` 同厂商兄弟域。
  - `cherry-ai.com`：主体「上海千彗科技有限公司」，NS `camille.dnspod.net` / `ives.dnspod.net`（DNSPod）。
  - `newapi.pro`：浙ICP备2025190188号-2 + 公网安备33010602014019号，正文 18816 中文字，主体 QuantumNous。**原在 `proxy-ai.yaml`，属误分类**。
  - `bigmodel.cn`：主体「北京智谱华章科技股份有限公司」。
  - `z.ai`：智谱国际品牌，NS `vip7.alidns.com` / `vip8.alidns.com`，页面 `lang=zh-CN`。
  - `ccswitch.io`：标题「CC Switch 官方网站 - AI 编程工具统一管理平台」，`lang=zh-CN`。**原在 `proxy-ai.yaml`，归属国内按用户裁定迁移**（无 ICP 备案，证据强度弱于其余项，已如实记录）。
- 迁移明细（`direct.yaml` 新增 3 组，共 19 条规则）：
  - 「国内 AI 平台（原 direct-ai.yaml 并入）」7 条：`deepseek.com` / `moonshot.cn` / `sensenova.cn` / `sensecore.cn` / `sensecoreapi.cn` / `cherry-ai.com` / `newapi.pro`。
  - 「智谱 AI / Z.ai（原 direct-ai.yaml 并入）」2 条：`bigmodel.cn` / `z.ai`。
  - 「AI 服务 / 工具（原 direct-ai.yaml 并入）」10 条：`sbyr.de5.net` / `model.uprime.cc.cd` / `agnes-ai.com` / `agnes-ai.space` / `openrouter.ai` / `openrouter.com` / `freemodel.dev` / `minimax.io` / `aihubmix.com` / `ccswitch.io`。
- 特殊处置（已在文件内注释标注）：`sbyr.de5.net` / `model.uprime.cc.cd` 原注释为「单独为 DNS 分组，给 DNS 服务器分配代理节点」，语义上需走代理；经用户明确裁定一并迁入 `direct.yaml`，未按原语义留在代理侧。
- 未迁移（维持 `proxy-ai.yaml`）：`ai.com` / `opencode.ai` / `mcp.context7.com` / `mcp.exa.ai` / `mcp.grep.app` / `models.dev` / `perplexity.ai` / `openclaw.ai` / `clawhub.ai` / `poe.com` / `poecdn.net` / `hf.space` / `hf.co` / `firecrawl.dev` / `tavily.com` / `skill.sh` / `io.net` 系 4 项（`ai.io.net`/`io.net`/`ionet.betteruptime.com`/`status.io.net`）/ `newapi.ai` / `parallel.ai` / `cua.ai` / `keenable.ai` / `flova.ai` / `lobehub.com` / `manus.space` / `agentlane.com` / `skills.sh` / `skill-history.com` / `browse.sh` / `mistral.ai` / `midjourney.com` / `unsloth.ai` / `jina.ai` / `pixpix.com` / `dify.ai` / `factory.ai` / `deepl.com` / `usemagpie.ai`。依据：均为海外主体（RDAP/NS 为 Cloudflare/AWS/Vercel/GoDaddy；页面 `lang=en` 且无中文主体），无国内归属实证。
- 文件删除与引用清理：`git rm direct-ai.yaml`；`README.md` 规则文件表删除 `direct-ai.yaml` 行、`direct.yaml` 说明补「含国内 AI 平台与可直连 AI 服务」；`config.yaml` 删除 `direct-ai` 的 rule-provider 定义（4 行）与 `- RULE-SET,direct-ai,可直连AI` 行；`AGENTS.md` 文件分类规则 `-ai.yaml` 条目改写为「需代理归 `proxy-ai.yaml`；可直连归 `direct.yaml`」；`.agents/skills/fill-domains-from-log/SKILL.md` 归类表同步。
- 自检结果：`find_duplicates.py` 跨文件重复 **0**，文件内 23 条为未跟踪 `config.yaml` 策略组名 / DNS 配置值噪声（历史基线，非规则重复）；被编辑 3 个 YAML `yaml.safe_load` 全部通过（`direct.yaml` payload 260 → **279**，`proxy-ai.yaml` 42 → **40**，`config.yaml` rules 42 / providers 34 且 `direct-ai` 在 providers 与 rules 中均已不存在）；19 条迁移规则经 `check_coverage.py` 复核全部 COVERED（covered 19 / uncovered 0 / brand-anchor 0）；`direct.yaml` 行内注释残留 0（本轮首次写入的 12 条行内注释已改为分组注释头，避免污染规则解析）。
- Git 操作链：见提交记录。

## 2026-11-22 漏网之鱼归类：昨日 11-21 日志 5 域名补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-11-21_09-05-48`（`cp -R` 自 `~/.config/clash.meta/logs`，只读源；共 4 个日志文件：`clashx.log` / `clashx_core_21_09-06-08.log` / `clashx_mihomo.log` / `clashx_mihomo_error.log`，`diff -rq` 与仓库侧无差异，无跨日常量）。
- 提取量：候选域名 14 个（`match Match` 13 / `oc-cn-domain` 1），主域归并 10 个；公网裸 IP 1（`8.8.8.8`，DNS）；skip-list 命中 14；manual 命中 0；伪域名 2、探针 0、私有 IP 0。
- `check_coverage` 判定：域名 covered 6 / uncovered 5（brand-anchor 1）；IP covered 1 / uncovered 0。
- 补录明细（5 域名，共 3 个文件）：
  - **`elebank.com`** → `hk-bank.yaml`「ELE Bank」组，原精确主机 `DOMAIN-SUFFIX,conn.broker.elebank.com` 由主域后缀取代（判据 1 BRAND-ANCHOR 命中 `hk-bank.yaml:44`，标签 `elebank` 逐字符相同；判据 2 同文件已有「ELE Bank」独立分组；命中 `app.elebank.com`(30) + `api.platform.elebank.com`(15) + `conf.platform.elebank.com`(1) + `update.platform.elebank.com`(1) 共 47 次，均为该行香港虚拟银行 App 接口；`check_coverage` 复核 `conn.broker.elebank.com` 仍由后缀规则覆盖）。
  - **`zoloz.com`** + **`zoloz.net`** → `alibaba.yaml`「支付宝 / 蚂蚁集团」组（RDAP 双实证：`zoloz.com` 注册商 CSC Corporate Domains、`zoloz.net` 注册商阿里云 HiChina，两者 NS 均为 `NS1-4.ALIPAY.COM` → 蚂蚁集团 ZOLOZ 实名认证服务；命中 `nearx-hk-sail-api.zoloz.com`(2) `match Match`、`hk-production-zmgs.zoloz.net`(8) `oc-cn-domain`，两域为同一服务的主域/TLD 变体，零歧义补录）。
  - **`duolingo.com`** → `proxy.yaml`「政府 / 教育 / 其他」组（RDAP Amazon Registrar + AWS DNS；多邻国语言学习 App，海外服务且大陆访问不稳；命中 `ios-api-2.duolingo.com`(2) + `localization-duostrings.duolingo.com`(3)；AGENTS.md 2026-10-28 兜底：海外杂项归 `proxy.yaml`）。
  - **`electrounlock.com`** → `proxy.yaml`「海外站点 / 工具」组（RDAP NameSilo + Cloudflare NS，DoH `172.67.181.249`/`104.21.75.205`；HTTP 首页 200 且正文 `unlock`/`IMEI`/`iPhone` 高频关键词，为海外手机 IMEI 解锁服务；命中 `www.electrounlock.com`(4)，firefox；无国内实证 → `proxy.yaml`）。
- 未收录及原因：covered 6 主域整批跳过 —— `rust-lang.org`（direct.yaml:284）、`wise.com`（us-payment.yaml:18）、`binance.info`（crypto.yaml:6）、`crunchyroll.com`（streaming.yaml:19）、`crypto.com`（crypto.yaml:21）、`8.8.8.8`（google.yaml:27 + dns.yaml:2）。
- 整批跳过（skip-list 14 项）：`app-ads-services.com` 系 3 子域 16 次（`odm` 12 / `muf` 3 / `odf` 1 — 移动广告聚合）、`appsflyersdk.com` 系 6 子域 8 次（AppsFlyer 归因 SDK）、`sg.mmstat.com`(5 — 友盟+ 统计)、`static.cloudflareinsights.com`(3 — reject 上游已收录)、`hibchr.com`(11) / `antpeak.com`(3) / `zorvian.com`(3 — 无主端点已裁决不归类)。
- 待人工确认：无新增，`issues-domain.md` 维持 0 项。
- 自检结果：`find_duplicates` 跨文件重复 **0**；intra-file 23 条全部为未跟踪 `config.yaml` 的策略组名/DNS 配置值噪声（历史基线，非规则重复）。被编辑 3 个文件（`hk-bank.yaml` payload 27 / `alibaba.yaml` payload 17 / `proxy.yaml` payload 1005）`yaml.safe_load` 全部通过。新增 5 域名 `check_coverage` 复核 covered 7 / uncovered 0。
- Git：main 提交 → push → 同步 `0 0`（AGENTS.md 同步延后：本轮无新增 skip-list 项，无需同步）。

## 2026-11-20 漏网之鱼归类：昨日 11-19 日志 5 域名补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-11-19_08-31-36` + `log/clashx-meta-log/2026-11-19_15-25-27` + `log/clashx-meta-log/2026-11-19_15-57-05`（cp 自 `~/.config/clash.meta/logs`，共 12 个日志文件）。
- 提取量：候选域名 17 个（`match Match` 16 / `oc-cn-domain` 1），主域归并 17 个；公网裸 IP 4（全为 DNS IP：`1.1.1.1`(17)/`8.8.8.8`(16)/`1.0.0.1`(6)/`8.8.4.4`(5)）；skip-list 命中 3（`sg.mmstat.com` 18 次、`x-marketing.fbthirdpartypixel.com` 8 次、`static.cloudflareinsights.com` 2 次）；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定：域名 covered 11 / uncovered 6（brand-anchor 2）；IP covered 4 / uncovered 0。
- 补录明细（5 域名，共 3 个文件）：
  - **`agnes-ai.space`** → `direct-ai.yaml`「DNS 分组」`agnes-ai.com` 旁（判据 1 同标签 TLD 变体：`agnes-ai.com` @ direct-ai.yaml:5 为 BRAND-ANCHOR，标签 "agnes-ai" 逐字符相同；命中 `cos-aigc-default.agnes-ai.space`(1)，AgnesCode Helper；零歧义补录）。
  - **`weather.gov.hk`** → `direct.yaml` 新增「香港政府服务（2026-11-20 漏网之鱼补录）」组（香港天文台天气数据 `data.weather.gov.hk`；gov.hk 为政府 TLD，取 `weather.gov.hk` 而非主域；命中 `data.weather.gov.hk`(3)，WeChatAppEx Helper；DoH Status 0 确认存活；香港政府服务直连可达，AGENTS.md：可稳定直连的杂项归 direct.yaml）。
  - **`orca.dev`** → `proxy.yaml` 新增「漏网之鱼（2026-11-20 补录）海外服务 / 工具」组（Orca — Agent Development Environment，ADE for coding agents，by Lovecast Inc. d/b/a Stably AI；RDAP Porkbun+Cloudflare NS，DoH `172.67.201.109`/`104.21.21.240`；命中 `orca.dev`(22)，Orca Helper(14)+Orca(8)；HTTP 标题 "Orca — The agent development environment" 双佐证；AGENTS.md 2026-10-28 兜底：海外杂项归 proxy.yaml）。
  - **`openmarket.xyz`** → 同上组（OpenMarket 金融交易平台——股票/加密货币/期货/期权/外汇/预测市场一体化；RDAP GoDaddy+Cloudflare NS，DoH `172.66.172.105`/`104.20.16.6`；命中 `openmarket.xyz`(4)，Electron(2)+curl(2)；HTTP 标题 "OpenMarket: the new interface to the world's markets" 双佐证；AGENTS.md 2026-10-28 兜底：海外杂项归 proxy.yaml）。
  - **`propelauth.com`** → 同上组（PropelAuth B2B 认证 SaaS；RDAP Squarespace Domains+AWS NS，DoH `76.76.21.21`(Vercel)；命中 `img.propelauth.com`(2)，firefox；AGENTS.md 2026-10-28 兜底：海外杂项归 proxy.yaml）。
- 未收录及原因：`ccwu.cc` 实际命中子域 `go.cfapi.ccwu.cc` 已被 proxy.yaml:49 `DOMAIN-SUFFIX,go.cfapi.ccwu.cc` 覆盖，BRAND-ANCHOR 为子域误报（非 TLD 变体），整批跳过；COVERED 11 个主域（`usemagpie.ai`/`jsdelivr.net`/`moonshot.cn`/`rdap.org`/`smjcdh.top`/`stlouisfed.org`/`githubusercontent.com`/`identitydigital.services`/`metaaivm.com`/`smallstrawberry.com`/`verisign.com`）整批跳过；4 个公网 IP 全 COVERED（dns.yaml/google.yaml/proxy.yaml）整批跳过。
- 整批跳过：skip-list 命中 3（`sg.mmstat.com` 18 次 — 广告/追踪类友盟+；`x-marketing.fbthirdpartypixel.com` 8 次 — Meta Pixel 追踪；`static.cloudflareinsights.com` 2 次 — reject.yaml 上游已收录）。
- 待人工确认：无新增，`issues-domain.md` 维持 0 项。
- 自检结果：`find_duplicates` 跨文件重复 **0**；intra-file 23 条全部为未跟踪 `config.yaml` 的策略组名/DNS 配置值噪声（历史基线，非规则重复）。被编辑 3 个文件（`direct-ai.yaml` payload 17 / `direct.yaml` payload 260 / `proxy.yaml` payload 1003）`yaml.safe_load` 全部通过。新增 5 域名 `check_coverage` 复核全覆盖。
- Git：main 提交 → push → 同步 `0 0`（AGENTS.md 同步延后：本轮无新增 skip-list 项，无需同步）。

## 2026-11-19 漏网之鱼归类：昨日 11-18 日志 6 域名补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-11-18_10-33-50` + `log/clashx-meta-log/2026-11-18_16-02-28`（cp 自 `~/.config/clash.meta/logs`，共 10 个日志文件）。
- 提取量：候选域名 7 个（`match Match` 6 / `oc-cn-domain` 1），主域归并 7 个；公网裸 IP 0；skip-list 命中 6（`hibchr.com` 14 次、`zorvian.com` 6 次、`antpeak.com` 5 次、`usercentrics.eu` ×3 子域各 1 次）；manual 命中 0；伪域名 2、探针 0、私有 IP 0。
- `check_coverage` 判定：covered 1（`rust-lang.org` @ direct.yaml:284）/ uncovered 6（brand-anchor 0）。
- 补录明细（6 域名，共 5 个文件）：
  - **`metaaivm.com`** → `meta.yaml`「Meta」组（判据 2：同厂商兄弟域 + 文件内既有 Meta 分组；RDAP NS = `A/B/C/D.NS.FACEBOOK.COM`，DoH CNAME `hatch.metaaivm.com` → `edge-metaclaw-http.c10r.facebook.com` → `57.144.135.197`，零歧义属 Meta AI 基础设施域；命中 `hatch.metaaivm.com`(1)，firefox）。
  - **`usemagpie.ai`** → `proxy-ai.yaml`「漏网之鱼（2026-11-07 补录）AI 翻译」组（Magpie macOS AI 翻译 App 自有域；RDAP Cloudflare Registrar 注册 + Cloudflare NS，DoH 解析 `172.67.175.136`/`104.21.91.163`；进程 `magpie`(24) + 域名语义双佐证；AGENTS.md 2026-10-28 兜底：无国内实证的海外 AI 服务归 proxy-ai.yaml）。
  - **`moonshot.cn`** → `direct-ai.yaml` 新增「Moonshot AI / 月之暗面 Kimi（2026-11-19 漏网之鱼补录）」组（月之暗面 AI，Kimi 智能助手；oc-cn-domain 命中确认国内服务走 DIRECT；DoH `status.moonshot.cn` CNAME → StatusPage/AWS `18.155.173.x`；进程 `magpie`(4)，Magpie App 查询 Moonshot API 状态页）。
  - **`rustup.rs`** → `direct.yaml`「开发者服务（2026-10-02 漏网之鱼补录）」组（判据 2/3：同厂商兄弟域 + 文件内既有成组约定，`rust-lang.org` + `crates.io` 已在同组；`rustup.rs` 是 Rust 官方工具链安装器，同一 Rust 基金会；命中 `sh.rustup.rs`(2)，curl；DoH CNAME → CloudFront `52.85.132.x`）。
  - **`stlouisfed.org`** → `proxy.yaml` 新增「漏网之鱼（2026-11-19 补录）海外服务 / 工具」组（美联储圣路易斯分行 FRED 经济数据；命中 `fred.stlouisfed.org`(2)，curl；DoH CNAME → Akamai Edge `23.52.223.185`；AGENTS.md 2026-10-28 兜底：海外杂项归 proxy.yaml）。
  - **`logo.dev`** → 同上组（Logo API 服务，开发者工具；命中 `img.logo.dev`(1)，node；DoH CNAME → CloudFront `18.155.173.x`；AGENTS.md 2026-10-28 兜底：海外杂项归 proxy.yaml）。
- 未收录及原因：`rust-lang.org` 已 COVERED（direct.yaml:284 `DOMAIN-SUFFIX,rust-lang.org`），整批跳过。
- 整批跳过：skip-list 命中 6（`hibchr.com` 14 次 / `zorvian.com` 6 次 / `antpeak.com` 5 次 — 无主端点已裁决不归类；`usercentrics.eu` ×3 子域 — 广告/追踪类 GDPR CMP 已裁决不落盘）。
- 待人工确认：无新增，`issues-domain.md` 维持 0 项。
- 自检结果：`find_duplicates` 跨文件重复 **0**；intra-file 23 条全部为未跟踪 `config.yaml` 的策略组名/DNS 配置值噪声（历史基线，非规则重复）。被编辑 5 个文件（`meta.yaml` payload 21 / `direct-ai.yaml` payload 17 / `direct.yaml` payload 259 / `proxy-ai.yaml` payload 32 / `proxy.yaml` payload 1002）`yaml.safe_load` 全部通过。新增 6 域名 `check_coverage` 复核全覆盖（covered 6 / uncovered 0）。
- Git：main 提交 → push → 同步 `0 0`（AGENTS.md 同步延后：本轮无新增 skip-list 项，无需同步）。

## 2026-11-18 AGENTS.md：同步仓库状态与已知问题更新（交互式轮）

- 数据来源：2026-11-18 仓库状态复核（`git status` / `find_duplicates.py` / 目录结构实查），非日志驱动。
- 更新内容：
  - 「常见坑」新增 **本机 `dig` 被 Clash fake-ip 接管** 条目：任何域名都答 `198.18.1.x`（NOERROR），不能当存在性/解析证据；须走 DoH 直连（`cloudflare-dns.com/dns-query`）或 ARIN RDAP（`rdap.arin.net/registry/ip/<ip>`），与 `.agents/memory/MEMORY.md` 既有补记对齐。
  - 「仓库状态」已知问题更新：`proxy.yaml` 原 `USER-AGENT,WhatsApp*` 误写分组注释头与 `direct.yaml` 原「腾讯云-香港」组，均已于 2026-10-28 重组修复，从「未修」改为「已修复」，并标注修复后注释头保留位置（`proxy.yaml:803` / `:823`、`direct.yaml:45` 等）。
  - 「仓库状态」新增 macOS `.DS_Store` 说明：由全局 `~/.gitignore_global` 忽略，项目级 `.gitignore` 未显式列出（2026-11-18 复核 21 个 `.DS_Store` 散落工作区，均未被 git 跟踪）。
  - 「仓库状态」新增 `.agents/memory/` 每日工作日志提交提醒：自动化轮生成后应及时精确 `git add` 提交推送，避免跨轮次积压（2026-11-18 复核：12 个日志文件未跟踪 + `MEMORY.md` 1 处未提交修改）。
- 未收录及原因：无（纯文档更新，不涉及域名规则）。
- 自检结果：`yaml.safe_load` 不适用（未改 YAML）；`find_duplicates` 跨文件重复 0、intra-file 23 条全部为 `config.yaml` 噪声（历史基线）；`duplicates.json` 增量 24 行（`claude.yaml` 新增 8 条规则的索引补全，随本轮提交）。
- Git：main 提交 → push → 校验 `0 0`。

## 2026-11-18 claude.yaml：按官方分流清单补齐 Claude Code 域名 + Anthropic IP 段（交互式轮）

- 数据来源：用户指定的第三方参考页 `https://ip.net.coffee/claude/site.html`（Anthropic / Claude Code 分流规则清单），非日志驱动；页面共列 24 个域名（去重后，含 4 个 `*.anthropic.com` 子域）+ 2 条 IP 段 + 3 条关键词/分类兜底，逐项经全库 grep 查重与 DoH/RDAP 验证后决定取舍：新增 6 域名 + 2 IP 段，既有覆盖 9、他文件已落盘 8、建议转其他文件 1。
- 补录明细（`claude.yaml`，payload 由 4 条扩至 12 条，原 4 条一条未动）：
  - 「Claude 主域 / Anthropic」组追加 `DOMAIN-SUFFIX,clau.de`（Claude 短域名，DoH 解析 `160.79.104.10` 即 Anthropic 自有段）。
  - 新增「MCP / 用户内容」组 3 条：`claudemcpclient.com`、`claudemcpcontent.com`（两域均 Cloudflare 正式委派，NS `isla/randy.ns.cloudflare.com`，apex 无 A/AAAA 属 API 型域名，故用 DOMAIN-SUFFIX 覆盖子域）、`claudeusercontent.com`（DoH 解析 `160.79.104.10`）。
  - 新增「CDN / 官方博客（精确主机）」组 2 条：`DOMAIN,anthropic.com.cdn.cloudflare.net`（先例 `openai.yaml:14` 的 `chat.openai.com.cdn.cloudflare.net`，同类 Cloudflare 回源主机）、`DOMAIN,anthropic-com.ghost.io`（官方博客 Ghost CMS，CNAME `ghost.map.fastly.net`，非 `.anthropic.com` 子域故后缀规则抓不到，必须精确主机）。
  - 新增「Anthropic 自有 IP 段兜底」组 2 条：`IP-CIDR,160.79.104.0/21,no-resolve`、`IP-CIDR6,2607:6bc0::/32,no-resolve`（ARIN RDAP 证实两段均登记于 `ANTHR5-ARIN`，/21 起止 `160.79.104.0`–`160.79.111.255`，与页面声明一致；仓库 IP-CIDR6 先例见 `telegram.yaml:51-55`）。
- 未收录及原因（24 域名中剩余 18 项 + 4 条非域名项）：
  - **既有规则已覆盖 9 项**：`anthropic.com` / `claude.ai` / `claude.com` 为 claude.yaml 原有条目；`cdn.anthropic.com`、`anthropic.auth0.com`、`mcp.anthropic.com`、`console.anthropic.com`、`workbench.anthropic.com` 均被 `DOMAIN-SUFFIX,anthropic.com` 吸收；`maps.googleapis.com` 被 `google.yaml:92` 的 `DOMAIN-SUFFIX,googleapis.com` 覆盖。
  - **他文件已落盘 8 项（不重复收录）**：`servd-anthropic-website.b-cdn.net`（`proxy.yaml:1008` `DOMAIN-SUFFIX,b-cdn.net` 已整体覆盖）、`sentry.io` / `intercom.io` / `intercomcdn.com`（`microsoft.yaml:84-89` 组）、`statsigapi.net`（`proxy.yaml:1038`）、`browser-intake-us5-datadoghq.com`（`proxy.yaml:29` 精确主机，另有 `datadoghq.com` 后缀 `proxy.yaml:40`）、`withpersona.com`（`proxy.yaml:1182`）、`cdn.usefathom.com`（`reject.yaml:28075` 已在阻断侧）。
  - **关键词 / 分类兜底不适用 3 项**：`DOMAIN-KEYWORD,datadog` / `sift` / `sentry` —— 本仓库无 DOMAIN-KEYWORD 兜底先例，且此类广域关键词会误命中无关域名，风险大于收益，不加。
  - **结构不兼容 2 项**：`IP-ASN,399358` —— 本仓库 40 余个规则文件无任何 IP-ASN 先例，且该类型依赖客户端内置 ASN 库，不加（现有 /21 + /32 已覆盖 Anthropic 主要流量）；`geosite:category-ntp` —— 仓库无 GEOSITE 规则先例，且 NTP 分流属客户端 rules 层配置（`config.yaml`）职责，不属于域名规则集的范畴。
  - **建议不落 claude.yaml 1 项**：`frompersona.com`（Persona KYC 邮件域，DoH 解析 `34.8.133.106`）系第三方厂商域名、服务于全部 Persona 客户而非 Claude 专有，按判据 2（同厂商兄弟域）应补在 `proxy.yaml` 的 `withpersona.com` 同级；本轮仅按授权范围改 `claude.yaml`，未动第二文件，待用户确认。
- 已知冲突提示（未处理，2026-11-18 复核修正）：`reject.yaml:140885` 的 `DOMAIN-SUFFIX,statsig.anthropic.com` 该主机经 Cloudflare DoH 与 Google DoH 双解析器查询均为 **NXDOMAIN**（历史端点，Anthropic 已弃用），规则存在但无实际影响；真正生效的阻断在 `reject.yaml:1988` `DOMAIN-SUFFIX,statsigapi.net`（另有 `:17699` `api.statsig.com`、`:17700` `api.statsigcdn.com`、`:48781` `events.statsigapi.net`），而 `config.yaml:832` 将 `RULE-SET,reject,REJECT` 置于 rules 首条，故 `proxy.yaml:1038` 的 `DOMAIN-SUFFIX,statsigapi.net` 实为宕空条目——Statsig 的功能开关/实验上报当前被整体阻断（SDK 失败即回落默认值，不影响核心对话）。reject.yaml 由 Actions 自动维护禁止编辑，此处仅记录。
- 自检结果：`yaml.safe_load` 通过；payload 12 条；文件内重复 0；跨文件重复 0（脚本排除 reject.yaml / config.yaml）。
- Git：main 提交 → push → 校验 `0 0`。

## 2026-11-16 漏网之鱼归类：11-14 遗留 + 昨日 11-15 日志 20 域名补录 + 26 skip-list（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-11-14_09-08-28`（上轮 11-15 cron 未运行导致的遗留，11-15 已 cp 未处理）+ `log/clashx-meta-log/2026-11-15_10-04-47`（本轮 cp 自 `~/.config/clash.meta/logs`，`diff -rq` 与源目录一致），共 8 个日志文件。
- 提取量：候选域名 97 个（`match Match` 97 / `oc-cn-domain` 0；11-14 32 个、11-15 65 个），主域归并 58 个（跨两日去重后 56 个）；公网裸 IP 0；skip-list 命中 23（11-14 10 个、11-15 13 个）；manual 命中 0；伪域名 0、探针 0、私有 IP 0。
- `check_coverage` 判定：域名 covered 10 / uncovered 46（brand-anchor 4 条，有效仅 `textnow.com`：`go.dev` 的 `go.com`/`go.jp` 为通用标签误报、`amplitude.com` 按广告追踪跳过）；IP 无候选。
- 补录明细（20 域名，共 2 个文件）：
  - **`proxy.yaml` 新增「漏网之鱼（2026-11-16 补录）开发者工具」组（7 域名）**：`rubygems.org`（Ruby 官方 gem 源，curl 89 次，直连首次 000 不稳定）、`ruby-lang.org`（`cache.ruby-lang.org` 4 次，同厂商兄弟域）、`python.org`（`www.` 4 次，同厂商 `pythonhosted.org` 已在 proxy.yaml「开发者工具」组，判据 2）、`sqlite.org`、`go.dev`（Google 域名；BRAND-ANCHOR `go.com`/`go.jp` 为通用标签误报，不采用）、`libssh2.org`、`ariadne.space`（`distfiles.ariadne.space` 开源 distfiles 镜像）——均为海外开发工具/包源，AGENTS.md 2026-10-28 兜底：无国内实证的海外杂项归 `proxy.yaml`。
  - **`proxy.yaml` 新增「漏网之鱼（2026-11-16 补录）海外服务 / 工具」组（9 域名）**：`ifixit.com`（iFixit 维修手册，6 子域 22 次 firefox）、`obsidianstats.com`（Obsidian 插件/主题目录站，WorkBuddy Helper 8 次）、`floccus.org`（Floccus 开源书签同步，Chrome(Aperitif) 2 次）、`pdfwork.com`（PDFWork 在线 PDF 工具站 6 次）、`storyblok.com`（Storyblok 无头 CMS，`a-us.` 5 次）、`eppo.cloud`（Eppo 特性开关/A-B 实验 SaaS，`fscdn.` 11 次；先例 `visualwebsiteoptimizer.com`(VWO) 同组）、`withpersona.com`（Persona 身份验证 KYC，6 子域 22 次）、`script.ac`（根域无 HTTP 响应 + RDAP 空 + `cadmus.script.ac` 404，无海外公司归属 → 按 2026-10-28 裁定归 proxy 不挂起）、`avacdn.net`（RDAP Amazon Registrar + AWS NS，S3/CloudFront `AccessDenied`，模板静态资源 CDN）。
  - **`proxy.yaml` 既有组追加 2 条**：`DOMAIN-SUFFIX,browser-intake-datadoghq.com` → 「漏网之鱼（2026-06-05 补录）」组 `datadoghq.com` 旁（判据 2 同厂商兄弟域，11-14 2 次 + 11-15 16 次）；`DOMAIN-SUFFIX,textnow.com` → 社交组 `textnow.me` 旁（判据 1 同标签 TLD 变体 BRAND-ANCHOR @ proxy.yaml:613，3 子域 31 次）。
  - **`direct.yaml`「开发工具 / 镜像加速」组追加**：`mirror.techrich.hk`（Techrich Mirror 香港开源镜像站，`Index of /` 直连 200，curl 22 次；按精确主机规则不加 `techrich.hk` 主域，避免覆盖非镜像主机）。
  - **`direct.yaml` 新增「其他国内站点（2026-11-16 漏网之鱼补录）」组**：`sysin.org`（SYStem INside 中文 macOS 软件站，firefox 3 次，直连 200）。
- skip-list 追加 26 条（全部 `skip` 模式，无 `manual`）：
  - 移动广告归因 / 广告 SDK 类 12 条：`appsflyersdk.com`（AppsFlyer，「11 子域 21 次）、`app-ads-services.com`（聚合广告服务，20 次）、`moloco.com`（Moloco 移动广告，10 次）、`adsmoloco.com`（3 次）、`inner-active.mobi`（InMobi 系，9 次）、`amazon-adsystem.com`（Amazon 广告，8 次）、`vungle.com`（4 次）、`fyber.com`（1 次）、`onelink.me`（AppsFlyer OneLink 归因，6 次）、`adj.st`（Adjust，3 次）、`pxf.io`（Partnerize 联盟，1 次）、`tiktokw.us`（TikTok 广告/分析，1 次）。
  - 风控指纹 / 设备指纹类 5 条：`perimeterx.net`（HUMAN/PerimeterX，11 次）、`px-cdn.net`（7 次）、`px-client.net`（2 次）、`fpcdn.io`、`fptls.com`（Fingerprint 设备指纹）。
  - 联盟追踪 / 隐私合规 / 埋点分析类 8 条：`impactcdn.com`、`impct.site`（RDAP Gandi+AWS NS，`d.impct.site` 返回 impact.com 典型 malformed-link 页）均为 impact.com 联盟追踪；`transcend-cdn.com`（Transcend 同意管理 SDK，先例 usercentrics.eu）；`mgln.ai`（Magellan AI 播客广告分析，RDAP Burning Barn LLC）；`amplitude.com`（Amplitude 产品分析，仅 `api.amplitude.com` 精确子域在库）；`51.la`（51.LA 站长统计）；`app-us1.com`（ActiveCampaign 邮件营销追踪 CDN）。
  - 无主端点 / 垃圾站 2 条：`crcldu.com`（NameCheap + Cloudflare NS + Varnish 403 + 与广告 SDK 同批，无产品指向）、`freeonlineapps.net`（免费在线工具聚合站 CDN，10 次无进程命中，疑广告分发）。
- 未收录及原因：`techrich.hk` 主域不单独收录（只用精确主机 `mirror.techrich.hk`，主域非镜像用途）；其余 uncovered 项全部落入上述补录或 skip-list。
- 待人工确认：无新增，`issues-domain.md` 维持 0 项（`script.ac`/`avacdn.net` 按 2026-10-28「无国内实证、无海外归属统一归 proxy，不再逐项挂起」裁定处理）。
- 整批跳过：COVERED 10 个主域（`supabase.com` / `supabase.io` / `rust-lang.org` / `rdap.org` / `verisign.com` / `pscp.tv` / `binance.info` / `crunchyroll.com` / `crypto.com` / `wise.com`）；skip-list 命中 23（`usercentrics.eu` ×6 子域、`hibchr.com` 8 次、`antpeak.com` 2 次、`zorvian.com` 2 次、`inmobi.com` 3 次、`sc-static.net` 7 次、`cloudflareinsights.com` 3 次、`clarity.ms` 2 次，另有 `bitphox.com` / `hisball.com` / `techvaso.com` / `tronyza.com` / `etahub.com` 各 1 次）。
- 自检结果：`find_duplicates` 跨文件重复 **0**；intra-file 23 条全部为未跟踪 `config.yaml` 的策略组名 / DNS 配置值噪声（历史基线，非规则重复）。被编辑 2 个文件（`proxy.yaml` payload 998 / `direct.yaml` payload 258）`yaml.safe_load` 全部通过。新增 20 域名 `check_coverage` 复核全覆盖（covered 20 / uncovered 0）。
- Git：main 提交 → push → 同步 `0 0`（AGENTS.md 同步延后：本轮新增 26 条 skip 类项，AGENTS.md「已裁决结论」清单为人类可读快照，automation 轮无法写受保护的 AGENTS.md，延后至交互式会话第 0 节对齐补齐）。

## 2026-11-14 漏网之鱼归类：11-12 遗留 + 昨日 11-13 日志 10 域名补录 + 6 skip-list（自动化轮）

- 数据来源：`log/clashx-meta-log/` 下 `2026-11-12_00-04-44` / `2026-11-12_01-05-15` / `2026-11-12_11-38-16` / `2026-11-12_21-14-05` / `2026-11-12_22-18-27` / `2026-11-12_23-00-27`（共 6 个目录，上轮中断遗留未归档）+ `2026-11-13_11-03-08`（cp 自 `~/.config/clash.meta/logs`），共 30 个日志文件。`diff -rq` 无新增差异（均为待处理存量）。
- 提取量：候选域名 43 个（`match Match` 40 / `oc-cn-domain` 3），主域归并 29 个；公网裸 IP 4 个（`match Match` 4 / `oc-cn-domain` 0，全为 DNS IP）；skip-list 命中 5（`hibchr.com` ×2 / `antpeak.com` ×1 / `zorvian.com` ×1 / `static.cloudflareinsights.com` ×1）；manual 命中 0；伪域名 1（`res.res`）、探针 0。
- `check_coverage` 判定：域名 covered 12 / uncovered 17（brand-anchor 5）；IP covered 4 / uncovered 0。
- 补录明细（10 域名，共 2 个文件）：
  - **`supabase.com` / `supabase.io`** → `proxy.yaml`（判据 1 同标签 TLD 变体：`supabase.co` @ proxy.yaml:63 为 BRAND-ANCHOR，标签「supabase」逐字符相同，补 .com / .io；命中 `api.supabase.com`(64) / `ph.supabase.com`(64) / `configcat.supabase.com`(46) / `ss.supabase.com`(11) / `supabase.com`(81) / `auth.supabase.io`(23)，进程 firefox / WorkBuddy AI Helper / Electron / sandbox-cli）
  - **`metabase.com`** → `proxy.yaml`「漏网之鱼（2026-11-14 补录）海外服务 / 工具」组（Metabase 美国开源 BI / 分析 SaaS，命中 `sp.`(8) / `cdn.`(2) / `status.`(2) / `www.`(2) / `product-analytics-ingestion.`(2)，firefox；AGENTS.md 2026-10-28 兜底：无国内实证海外杂项归 proxy.yaml）
  - **`pwnedpasswords.com`** → 同上组（Have I Been Pwned 密码查询 API，命中 `api.pwnedpasswords.com`(6)，firefox，海外安全服务）
  - **`ghproxy.net`** → 同上组（GitHub 代理镜像加速服务，命中 `ghproxy.net`(3)，git-remote-http(2)/curl(1)，海外）
  - **`cortexanalytics.app`** → 同上组（分析平台，命中 `www.cortexanalytics.app`(2)，firefox，海外）
  - **`visualwebsiteoptimizer.com`** → 同上组（VWO A/B 测试工具，命中 `dev.visualwebsiteoptimizer.com`(2)，firefox，海外）
  - **`zencdn.net`** → 同上组（Video.js 开源播放器 CDN，命中 `vjs.zencdn.net`(2)，firefox，海外）
  - **`fastgit.org`** → 同上组（GitHub 镜像加速，命中 `hub.fastgit.org`(1)，curl，海外）
  - **`rdap.nic.ms`** → `direct.yaml` 新增「域名查询 / RDAP（2026-11-14 漏网之鱼补录）」组（`.ms` TLD 注册局 RDAP 端点，命中 `rdap.nic.ms`(1)，curl；同组已有 `DOMAIN,rdap.nic.download` / `DOMAIN,rdap.nic.fit` 同类先例；用 `DOMAIN` 精确主机而非 `DOMAIN-SUFFIX,nic.ms` 避免覆盖全 nic 泛用域）
- skip-list 追加 6 条：
  - `bitphox.com` `skip`：无主端点（NameCheap 注册 + Cloudflare NS + 首页 429 + Chrome `context deadline exceeded` + curl 无产品指向，同 antpeak/hibchr/zorvian 特征），不归类
  - `hisball.com` `skip`：无主端点（同 bitphox.com 特征；命中 `plus.hisball.com`，Chrome timeout）
  - `techvaso.com` `skip`：无主端点（同特征；DoH 空响应 + 首页空）
  - `tronyza.com` `skip`：无主端点（同特征；Chrome timeout）
  - `usercentrics.eu` `skip`：广告/追踪类（GDPR 同意管理平台 CMP，先例 cookieyes.com，命中 `consent-api.service.consent.` / `aggregator.service.` / `api.` / `app.` 共 13 次 firefox），整批不落盘
  - `unifyintent.com` `skip`：广告/追踪类（营销意图追踪平台，`tag.unifyintent.com` 为追踪标签端点，命中 api(4)+tag(2) firefox），整批不落盘
- 未收录及原因：
  - BRAND-ANCHOR `ccwu.cc`：上轮（2026-11-12）已定案不升级主域——唯一命中子域 `go.cfapi.ccwu.cc` 已被 proxy.yaml `DOMAIN-SUFFIX,go.cfapi.ccwu.cc` 覆盖；本轮又命中 3 次，维持不升级（避免冗余覆盖）。
  - 4 个 DNS IP（`1.1.1.1` / `8.8.8.8` / `1.0.0.1` / `8.8.4.4`）已由 `dns.yaml` / `google.yaml` 覆盖。
- 待人工确认：无新增，`issues-domain.md` 维持 0 项。
- 整批跳过：COVERED 12 个主域（`rdap.org` / `verisign.com` / `jsdelivr.net` / `binance.info` / `crunchyroll.com` / `crypto.com` / `smjcdh.top` / `wise.com` / `ddnsto.com` / `bilibili.com` / `rust-lang.org` / `smallstrawberry.com`）；skip-list 命中 5（见上）；manual 命中 0；伪域名 1（`res.res`）、探针 0。
- 自检结果：`find_duplicates` 跨文件重复 **0**；intra-file 23 条全部为未跟踪 `config.yaml` 的策略组名 / DNS 配置值噪声（历史基线，非规则重复）。被编辑 2 个文件（`proxy.yaml` / `direct.yaml`）`yaml.safe_load` 全部通过。新增 10 域名 `check_coverage` 复核全覆盖（covered 10 / uncovered 0）。
- Git：main 提交（见下）→ push → 同步 `0 0`（AGENTS.md 同步延后：本轮新增 6 条 skip-list `skip` 项，AGENTS.md「已裁决结论」清单为人类可读快照，automation 轮无法写受保护的 AGENTS.md，延后至交互式会话第 0 节对齐补齐）。

## 2026-11-12 漏网之鱼归类：11-09 遗留 + 11-11 日志 69 域名补录 + 4 skip-list（自动化轮）

- 数据来源：`log/clashx-meta-log/` 下 `2026-11-09_09-29-38`（5 个日志文件，上轮中断遗留）、`2026-11-11_10-00-17` / `2026-11-11_11-41-36` / `2026-11-11_14-46-09` / `2026-11-11_14-47-08` / `2026-11-11_21-56-21` / `2026-11-11_22-05-46` / `2026-11-11_23-07-58`（共 7 个目录，cp 自 `~/.config/clash.meta/logs`），以及仓库根散落 8 个 10 月 `.log` 文件（历史遗留未归档），共 42 个日志文件。
- 提取量：候选域名 90 个（`match Match` 85 / `oc-cn-domain` 5），公网裸 IP 57 个（`match Match` 57 / `oc-cn-domain` 0）；skip-list 命中 4（`hibchr.com` ×2 / `antpeak.com` ×1 / `zorvian.com` ×1）；伪域名 20、探针 0；manual 命中 0。
- `check_coverage` 判定：域名 covered 5 / uncovered 71（brand-anchor 2）；IP covered 4 / uncovered 53。
- 补录明细（69 域名，共 3 个文件）：
  - **BitTorrent Tracker 组**（58 域名 → `proxy.yaml` 新增「BitTorrent Tracker（2026-11-12 补录）DownloadService 进程」组）：全部 DownloadService 进程命中，为 BitTorrent 公共 tracker 端点，海外主机需代理。含 `abcvg.info` / `gbitt.info` / `anirena.com` / `itzmx.com` / `dler.org` / `coalition.space` / `hama3.net` / `imgoingto.icu` / `iriseden.eu` / `iriseden.fr` / `lilithraws.cf` / `mapfactor.com` / `nanoha.org` / `nitrix.me` / `orel.ru` / `tamersunion.org` / `thetracker.org` / `wwwww.wtf` / `torrent.eu.org`（`eu.org` 为免费域名注册局，改用独立注册的 `torrent.eu.org` 子域避免覆盖全 eu.org）/ `bt4g.com` / `cili001.com` / `darmowy-torrent.pl` / `desync.com` / `files.fm` / `filetracker.xyz` / `ipv6tracker.ru` / `moeking.me` / `opentracker.xyz` / `publictracker.xyz` / `realliferpg.de` / `stealth.si` / `tace.ru` / `tfile.co` / `torrentsmd.com` / `tracker.wf` / `trackerfix.com` / `demonii.com` / `explodie.org` / `newtoncity.org` / `opentor.org` / `tracker.army` / `zsw.ca` / `monocul.us` / `wassermann.online` / `arenabg.com` / `engplus.ru` / `foreverpirates.co` / `heihachi.pw` / `monitorit4.me` / `openbittorrent.com` / `opentrackr.org` / `shkinev.me` / `sleepyinternetfun.xyz` / `theoks.net` / `ufibox.com` / `vibe.community` / `nyaatracker.com` / `transmissionbt.com`（AGENTS.md 2026-10-28 兜底规则：无国内实证的海外杂项统一归 proxy.yaml；DownloadService 进程 + tracker/torrent 域名语义双佐证）。
  - **海外工具 / 服务组**（10 域名 → `proxy.yaml` 新增「漏网之鱼（2026-11-12 补录）海外工具 / 服务」组）：
    - `macupdate.com`（MacUpdate Mac 软件目录，RDAP: NameCheap + Cloudflare NS，firefox 28 次命中）
    - `sftcdn.net`（Software.fr CDN，firefox 8 次命中）
    - `stockanalysis.com`（Stock Analysis 美股数据站，Chrome 8 次命中）
    - `tipranks.com`（TipRanks 以色列股票评级站，Chrome 1 次命中）
    - `fonts.net`（Monotype Fonts CDN，firefox 1 次命中）
    - `snapi.dev`（开发者 API，RDAP: GoDaddy + DigitalOcean NS，curl 2 / Chrome 1 次命中）
    - `dlcdnimgs.asus.com` / `odinapi.asus.com` / `demeter.asus.com` / `mwservice.asus.com`（ASUS 在线服务，firefox 共 8 次命中；BRAND-ANCHOR `router.asus.com` @ lan.yaml 为 `DOMAIN` 精确主机规则，判据 8 ≠ 主域覆盖；不使用 `DOMAIN-SUFFIX,asus.com` 主域避免与 lan.yaml 语义冲突，改用 4 个精确子域；AGENTS.md 判据 5 品牌字面在域内 + 无 asus.yaml 厂商文件 + 2026-10-28 裁定不新建厂商文件 → proxy.yaml）
  - `appcenter.ms` → `microsoft.yaml`「开发者 / VS / MSDN」组（RDAP: MarkMonitor 注册商 + Azure NS = Microsoft Visual Studio App Center；Thunder 进程 9 次命中，oc-cn-domain 类别；判据 5 品牌字面 + microsoft.yaml 已落盘）
- skip-list 追加 4 条：
  - `res.res` `skip`：伪域名（`.res` 非有效 TLD，`res.res.res.res` DownloadService 119 次命中，脚本未过滤已人工识别）
  - `clickiocmp.com` `skip`：广告/追踪类（ClickIO CMP 广告变现平台，firefox 12 次）
  - `investingchannel.com` `skip`：广告/追踪类（InvestingChannel 金融广告网络，Chrome 4 次）
  - `arturito.cloud` `skip`：广告/追踪类（analytics.arturito.cloud 分析追踪端点，firefox 2 次）
- 未收录及原因：
  - BRAND-ANCHOR `ccwu.cc`：`go.cfapi.ccwu.cc` @ proxy.yaml `DOMAIN-SUFFIX` 已覆盖唯一命中子域 `go.cfapi.ccwu.cc`(2)；RDAP: Porkbun + DNSHE NS，隐私保护无其他子域证据，不升级为主域（避免冗余覆盖）。
  - 53 个公网 IP 全部 DownloadService 进程（torrent tracker IP），判据 7 无同厂商 IP 分组已存在，不归类。
  - 4 个 DNS IP（`8.8.8.8` / `1.1.1.1` / `8.8.4.4` / `1.0.0.1`）已由 `dns.yaml` / `google.yaml` 覆盖。
- 待人工确认：无新增，`issues-domain.md` 维持 0 项。
- 整批跳过：COVERED 5 个主域（`jsdelivr.net` / `smjcdh.top` / `githubusercontent.com` / `rdap.org` / `smallstrawberry.com`）；skip-list 命中 4（`hibchr.com` ×2 / `antpeak.com` ×1 / `zorvian.com` ×1）；manual 命中 0；伪域名 20（含本轮新增 `res.res`）。
- 自检结果：`find_duplicates` 跨文件重复 **0**；intra-file 23 条全部为未跟踪 `config.yaml` 的策略组名 / DNS 配置值噪声（历史基线，非规则重复）。被编辑 2 个文件 `yaml.safe_load` 全部通过。
- Git：main 提交（见下方）→ push → 同步 `0 0`（AGENTS.md 同步延后：本轮新增 4 条 skip-list `skip` 项 + 69 域名补录，AGENTS.md「已裁决结论」清单无须镜像 skip 类项）。

## 2026-11-09 漏网之鱼归类：昨日 11-08 日志 1 域名升级 + 3 Telegram IP 补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-11-08_09-22-29`（4 个日志文件，cp 自 `~/.config/clash.meta/logs`）。提取去重后候选主域 18 个（域名候选 82：`match Match` 3 / `oc-cn-domain` 79），公网裸 IP 5 个（`match Match` 5 / `oc-cn-domain` 0）；`check_coverage` 判定域名 covered 17 / uncovered 1（brand-anchor 1），IP covered 2 / uncovered 3。
- 补录明细（1 域名规则升级 + 3 IP-CIDR，共 2 个文件）：
  - `sectigo.com` → `proxy.yaml`「漏网之鱼（2026-09-29 补录）证书验证」组：将原有 `DOMAIN,crt.sectigo.com` 升级为 `DOMAIN-SUFFIX,sectigo.com`（判据 5 品牌字面在域内 + proxy.yaml 已落盘；BRAND-ANCHOR `crt.sectigo.com` 同标签；命中子域 `ocsp.sectigo.com`(1)，进程 `trustd` macOS 证书 OCSP 校验；Sectigo 为知名证书颁发机构，升级后覆盖 crt/ocsp 等全部子域）
  - 3 个 `IP-CIDR/32` → `telegram.yaml`「漏网之鱼（2026-11-07 补录）Telegram 进程硬编码连接 IP」组：`208.37.188.5` / `208.53.147.5` / `208.229.220.5`（判据 7：telegram.yaml 已有 IP-CIDR 分组且含同 `208.x.x.x` 段；全部 Telegram 进程命中，各 2 次）
- 未收录及原因：2 个 DNS IP（`1.1.1.1`(7) / `8.8.8.8`(5)）已由 `dns.yaml` 覆盖。
- 待人工确认：无新增，`issues-domain.md` 维持 0 项。
- 整批跳过：COVERED 17 个主域（`hdslb.com` / `bilibili.com` / `bilivideo.com` / `qlogo.cn` / `bilivideo.cn` / `jsdelivr.net` / `mountaintoys.cn` / `ntp.org.cn` / `biligame.com` / `biliimg.com` / `digicert.cn` / `weixinbridge.com` / `mozgcp.net` / `oceanengine.com` / `qpic.cn` / `servicewechat.com` / `yhgfb-cn-static.com`）；skip-list 命中 1（`etahub.com` ×6 firefox，reject 上游已收录）；manual 命中 0；伪域名 3、探针 0。
- 自检结果：`find_duplicates` 跨文件重复 **0**；intra-file 23 条全部为未跟踪 `config.yaml` 的策略组名 / DNS 配置值噪声（历史基线，非规则重复）。被编辑 2 个文件 `yaml.safe_load` 全部通过。
- Git：main 提交（见下方）→ push → 同步 `0 0`（AGENTS.md 同步延后：本轮无新已裁决 manual/skip 项，skip-list 无变更）。

## 2026-11-08 漏网之鱼归类：昨日 11-07 日志 3 域名补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-11-07_08-55-11`（5 个日志文件，cp 自 `~/.config/clash.meta/logs`）。提取去重后候选主域 21 个（域名候选 90：`match Match` 4 / `oc-cn-domain` 86），公网裸 IP 0 个；`check_coverage` 判定 covered 18 / uncovered 3（brand-anchor 0）。
- 补录明细（3 域名，2 个文件）：
  - `csdn.net` → `direct.yaml`「开发者服务」组（CSDN 国内开发者技术社区，域名语义明确；命中子域 `blog.csdn.net`(2)，进程 WorkBuddy AI Helper；AGENTS.md 2026-10-28 裁定高度归属国内归 direct.yaml）
  - `cnblogs.com` → `direct.yaml`「开发者服务」组（博客园国内开发者博客平台；命中子域 `www.cnblogs.com`(1)，进程 WorkBuddy AI Helper；同上裁定）
  - `mozgcp.net` → `firefox.yaml`「Mozilla 服务域名」组（判据 5：品牌字面"moz"在域内 + firefox.yaml 已落盘含 mozilla.com/net/org；命中子域 `prod.ohttp-gateway.prod.webservices.mozgcp.net`(1)，进程 firefox，OHTTP 隐私网关端点）
- 未收录及原因：无其他未覆盖项。
- 待人工确认：无新增，`issues-domain.md` 维持 0 项。
- 整批跳过：COVERED 18 个主域（`bilibili.com` / `hdslb.com` / `bilivideo.com` / `qlogo.cn` / `mountaintoys.cn` / `ntp.org.cn` / `weixinbridge.com` / `digicert.cn` / `qpic.cn` / `bilivideo.cn` / `weixin.com` / `biligame.com` / `rdap.org` / `verisign.com` / `hackt1vator.com` / `biliimg.com` / `oceanengine.com` / `servicewechat.com`）；skip-list 命中 0；manual 命中 0；伪域名 2、探针 0。
- 自检结果：`find_duplicates` 跨文件重复 **0**；intra-file 23 条全部为未跟踪 `config.yaml` 的策略组名 / DNS 配置值噪声（历史基线，非规则重复）。被编辑 2 个文件 `yaml.safe_load` 全部通过。
- Git：main 提交 → push → 同步 `0 0`（AGENTS.md 同步延后：本轮无新已裁决 manual/skip 项，skip-list 无变更）。

## 2026-11-07 漏网之鱼归类：昨日 11-06 日志 2 域名 + 32 Telegram IP 补录（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-11-06_09-11-26`（6 个日志文件，cp 自 `~/.config/clash.meta/logs`）。提取去重后候选主域 29 个（域名候选 50：`match Match` 11 / `oc-cn-domain` 39），公网裸 IP 34 个（`match Match` 34 / `oc-cn-domain` 0）；`check_coverage` 判定域名 covered 27 / uncovered 2（brand-anchor 0），IP covered 2 / uncovered 32。
- 补录明细（2 域名 + 32 IP-CIDR，共 3 个文件）：
  - `deepl.com` → `proxy-ai.yaml` 新增「AI 翻译」组（DeepL 知名 AI 翻译服务，域名语义明确 + firefox 进程 2 次命中；AGENTS.md「AI 服务按可直连/需代理拆分」，DeepL 需代理 → proxy-ai.yaml）
  - `hackt1vator.com` → `proxy.yaml` 新增「iOS 激活工具」组（RDAP: Hostinger operations UAB 注册商立陶宛 + NS `NS1/NS2.DNS-PARKING.COM`；DoH: A 记录 `148.135.128.87` / `92.112.198.44`；HTTP 200 title "Home - Hackt1vator" desc "free untethered Hello and MDM activation tool for iOS 8+"；curl 进程 1 次；per 2026-10-28 兜底规则海外杂项归 proxy.yaml）
  - 32 个 IP-CIDR/32 → `telegram.yaml` 新增「Telegram 进程硬编码连接 IP」组（判据 7：telegram.yaml 已有 IP-CIDR 分组；全部 Telegram 进程命中；含 208.x.x.x 段 17 个、16.x.x.x 段 4 个、128.x.x.x 段 2 个、其他 9 个含 .0 网络地址 5 个 `2.0.0.0`/`4.0.0.0`/`7.0.0.0`/`9.0.0.0`/`11.0.0.0`）
- 未收录及原因：2 个 DNS IP（`1.1.1.1` / `8.8.8.8`）已由 `dns.yaml` 覆盖。
- 待人工确认：无新增，`issues-domain.md` 维持 0 项。
- 整批跳过：COVERED 27 个主域（`fast.com` / `bilibili.com` / `hdslb.com` / `jsdelivr.net` / `weixinbridge.com` / `qlogo.cn` / `ntp.org.cn` / `digicert.cn` / `ip138.com` / `mountaintoys.cn` / `qpic.cn` / `bilivideo.cn` / `bilivideo.com` / `127.net` / `binance.info` / `cloudflare-cn.com` / `crunchyroll.com` / `crypto.com` / `ip.cn` / `qualcomm.cn` / `wise.com` / `biligame.com` / `githubusercontent.com` / `netflix.com` / `oceanengine.com` / `wechat.com` / `yhgfb-cn-static.com`）；skip-list 命中 7（`hibchr.com` ×4 / `metadotcom.fbthirdpartypixel.com` ×3 / `sc-static.net` ×2 / `antpeak.com` ×1 / `static.cloudflareinsights.com` ×1 / `zorvian.com` ×1）；manual 命中 0；伪域名 0、探针 0。
- 自检结果：`find_duplicates` 跨文件重复 **0**；intra-file 23 条全部为未跟踪 `config.yaml` 的策略组名 / DNS 配置值噪声（历史基线，非规则重复）。被编辑 3 个文件 `yaml.safe_load` 全部通过。
- Git：main 提交 → push → 同步 `0 0`（AGENTS.md 同步延后：本轮无新已裁决 manual/skip 项，skip-list 无变更）。

## 2026-11-06 `muse.ai` 归属纠正：proxy-ai.yaml → meta.yaml（交互轮）

- 触发：用户指出 `muse.ai` 属 Meta，要求连同其余 Meta 系域名一并迁入 `meta.yaml`。
- 归属证据（DoH `dns.google` 实测）：`www.muse.ai` CNAME → `star.c10r.facebook.com`（Meta 边缘节点命名）；apex A → `57.144.134.141`，落于 Meta 边缘段 `57.144.0.0/16`。判据 2「同厂商兄弟域」成立，非"AI 服务"泛化归类。
- 迁移明细：`muse.ai` 从 `proxy-ai.yaml`「漏网之鱼（2026-09-29 补录）AI 服务」组移除（该组为按补录批次建的杂项桶，无产品语义），落 `meta.yaml` 新增 `# === Meta Muse ===` 组（`DOMAIN-SUFFIX,muse.ai`），置于 Meta 品牌域与 Meta IP 段之间。
- 其余 Meta 系域名核查：对全部非 `reject.yaml` 规则文件按 `facebook` / `fbcdn` / `fbsbx` / `instagram` / `whatsapp` / `threads` / `messenger` / `wa.me` / `metamail` / `facebookmail` / `meta.ai` / `meta.com` / `oculus` / `wit.ai` / `internet.org` / `workplace` / `llama` / `novi` / `diem` / `fburl` / `fb.watch` 逐一 grep，**未发现 meta.yaml 之外的 Meta 域名**——`meta.yaml` 已含现有全量（18 个域名 + 15 条 IP-CIDR）。`reject.yaml` 按仓库纪律不参与比对、不编辑（其内 `*.facebook.com` / `*.whatsapp.net` 等为上游广告追踪条目，`rules` 首条优先级更高，无需搬运）。
- 自检结果：`meta.yaml` payload 33 → 34（域名 18 → 19），`proxy-ai.yaml` payload 41 → 40；两文件 `yaml.safe_load` 均通过；全库 `muse.ai` 落点唯一（`meta.yaml:23`）；未新增跨文件重复。
- 遗留观察（未改动）：`meta.yaml` IP-CIDR 列表缺 `57.144.0.0/16`（本次实测到 `muse.ai` apex A 记录所在段）。因 `DOMAIN-SUFFIX,muse.ai` 已覆盖域名流量，裸 IP 命中不构成实际缺口，故未擅自扩段；如需补齐可作独立变更。

## 2026-11-06 漏网之鱼归类：昨日 11-05 日志 9 域名补录 + 1 项 skip-list（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-11-05_08-35-48`（5 个日志文件，cp 自 `~/.config/clash.meta/logs`）。提取去重后候选主域 33 个（域名候选 119：`match Match` 12 / `oc-cn-domain` 107），公网裸 IP 3 个（`match Match` 3 / `oc-cn-domain` 0）；`check_coverage` 判定 covered 24 / uncovered 9（brand-anchor 2）。
- 补录明细（9 域名，3 个文件）：
  - `whatsapp.net` → `meta.yaml`（判据 1 BRAND-ANCHOR `whatsapp.com` 同标签 TLD 变体，标签 `whatsapp` 逐字符相同；命中子域 `static.whatsapp.net`(5) / `crashlogs.whatsapp.net`(1)）
  - `wa.me` → `meta.yaml`（判据 2 WhatsApp 官方短链服务，`whatsapp.com` 已在文件内；命中 1 次）
  - `fenqile.com` → `direct.yaml` 新增「分期乐 / 乐信 LexinFintech」组（分期乐，国内金融科技 / 分期购物平台，域名语义明确；命中子域 `coss-platform.`(48) / `dc.`(20) / `coss-ec.`(12) / `passport.`(2) / `pay.m.`(2) 等，进程 firefox）
  - `fenqile.cn` → 同组（判据 1 同标签 `.cn` 变体，标签 `fenqile` 逐字符相同；命中 `cres1.`(20) / `cres2.`(4) / `cecfui.`(2)）
  - `lexin.com` → 同组（乐信 LexinFintech Holdings，fenqile 母公司；命中 `m.lexin.com`(2) / `www.lexin.com`(2)）
  - `dlife.cn` → `direct.yaml` 新增「其他国内站点」组（`.cn` 域名归 direct，AGENTS.md 2026-10-28 裁定；命中 `id.dlife.cn`(2)）
  - `rdap.nic.fit` → `direct.yaml` 新增「域名查询 / RDAP」组（`.fit` TLD 注册局 RDAP 端点，agent 自用查询，curl 进程 1 次；同 `rdap.nic.download` / `rdap.registry.cloud` 模式，`DOMAIN` 精确主机规则）
  - `datatables.net` → `proxy.yaml` 新增「海外 CDN / 工具」组（`cdn.datatables.net` DataTables jQuery 插件 CDN，国际开源 CDN，进程 firefox 10 次）
- skip-list 追加 1 条 `skip`：`example.com`（IANA 保留测试域名 RFC 2606，非真实服务，不归类）。
- 未收录及原因：3 个公网 IP（`188.0.10.94` / `32.194.145.39` / `7.0.0.0`，各 1 次命中无进程，判据 7 无同厂商 IP 分组，不归类）。
- 待人工确认：无新增，`issues-domain.md` 维持 0 项。
- 整批跳过：COVERED 24 个主域（`hdslb.com` / `bilibili.com` / `zhipin.com` / `qlogo.cn` / `weixinbridge.com` / `bilivideo.com` / `baidu.com` / `qpic.cn` / `mountaintoys.cn` / `bilivideo.cn` / `ntp.org.cn` / `digicert.cn` / `bosszhipin.com` / `sickw.com` / `rdap.org` / `weixin.com` / `189.cn` / `biligame.com` / `geetest.com` / `identitydigital.services` / `verisign.com` / `electronic.us` / `pi.dev` / `servicewechat.com`）；skip-list 命中 9（`clarity.ms` ×6 / `hibchr.com` ×2 / `zorvian.com` ×1 / `antpeak.com` ×1）；manual 命中 0；伪域名 12、探针 0。
- 自检结果：`find_duplicates` 跨文件重复 **0**；intra-file 23 条全部为未跟踪 `config.yaml` 的策略组名 / DNS 配置值噪声（历史基线，非规则重复）。被编辑 3 个文件 `yaml.safe_load` 全部通过。
- Git：main 提交 → push → 同步 `0 0`（AGENTS.md 同步延后：本轮 skip-list 1 条 `skip` 为保留测试域名，AGENTS.md「已裁决结论」清单无须镜像）。

## 2026-11-05 漏网之鱼归类：11-02~11-04 存量+昨日日志 20 域名 + 1 IP 补录，2 项 skip-list（自动化轮）

- 数据来源：`log/clashx-meta-log/` 下 `2026-11-02_07-30-52`（4 个日志文件）、`2026-11-02_21-14-27`（4 个）、`2026-11-02_22-15-14`（4 个）、`2026-11-03_07-52-06`（4 个）、`2026-11-04_08-31-53`（6 个），共 22 个日志文件。前四个是上轮 cron 未归档的存量（11-02 ×3、11-03 ×1），按 skill 第 1 节纳入本轮提取；昨日（11-04）日志为主任务，从 `~/.config/clash.meta/logs` cp 复制。
- 提取量：五目录合并去重后候选主域 54 个（域名候选 224：`match Match` 26 / `oc-cn-domain` 198），公网裸 IP 7 个（`match Match` 7 / `oc-cn-domain` 0）；`check_coverage` 判定 covered 32 / uncovered 22（brand-anchor 12）。
- 补录明细（20 域名 + 1 IP-CIDR，共 6 个文件）：
  - `imobie.com` + `imobie-resource.com` → `direct.yaml`（进程 AnyUnlock = iMobie 产品 + 文件内已有 `focusee.imobie.com` / `focusee.imobie-resource.com` 子域规则，判据 2 同厂商兄弟域，扩展为主域 `DOMAIN-SUFFIX` 覆盖 `dl.imobie.com` 等漏网子域）
  - `sandai.net` → `direct.yaml` 新增「迅雷 / Thunder」组（oc-cn-domain 命中，中国下载服务，进程 App Cleaner 9）
  - `hunyuan.tencent.com` → `tencent.yaml` 新增「腾讯混元 AI」组（判据 6 `*.tencent.com` 精确子域安全区，命中 `cdn-hybrid-prod.hunyuan.tencent.com`）
  - `cherry-ai.com` → `direct-ai.yaml`（Cherry Studio AI 客户端，RDAP registrar DNSPod = 中国注册商，可直连）
  - `dify.ai` → `proxy-ai.yaml`（Dify LLM 开发平台国际域名，RDAP registrant Luyu Zhang + Cloudflare NS，需代理）
  - `factory.ai` → `proxy-ai.yaml`（Factory AI 开发平台，RDAP registrant Matan Grinberg + AWS NS，美国公司，需代理）
  - `nektony.com` + `electronic.us` + `devmate.com` + `mole.fit` + `pi.dev` → `proxy.yaml`「Mac 软件 / 工具」组（Nektony Mac 卸载工具公司 / CDN Push Zone / Devmate 应用更新平台 Paddle 旗下 / Mole 应用 Vercel NS / "Pi" web 应用 Cloudflare NS，均为海外，不新建厂商文件）
  - `imeicheckpro.com` + `imeipro.info` + `sickw.com` + `ifreeicloud.co.uk` → `proxy.yaml`「IMEI / iCloud 检查服务」组（海外 IMEI/iCloud 检查服务，firefox 进程）
  - `vk.com` + `er-api.com` + `frankfurter.app` + `geojs.io` → `proxy.yaml`「海外杂项」组（VK 俄罗斯社交平台 / 汇率 API Electron 进程 / ECB 汇率 API / GeoIP 服务）
  - `194.221.250.50/32` → `telegram.yaml`（IP-CIDR，Telegram 进程 1061 次命中，未覆盖）
- skip-list 追加 2 条 `skip`：`cookieyes.com`（广告/追踪类，Cookie consent 管理 + `log.cookieyes.com` 追踪端点，整批不落盘）；`cdn-cookieyes.com`（同上 CDN 端点）。
- 未收录及原因：4 个 DNS IP（`1.1.1.1` / `8.8.8.8` / `1.0.0.1` / `8.8.4.4`）已由 `dns.yaml` 覆盖；2 个 Cloudflare CDN IP（`104.21.53.26` / `172.67.212.194`）为通用 CF IP，无法归属特定服务，不归类。
- 待人工确认：无新增，`issues-domain.md` 维持 0 项。
- 整批跳过：COVERED 32 个主域（`hdslb.com` / `bilibili.com` / `qlogo.cn` / `bilivideo.com` / `mountaintoys.cn` / `i4.cn` / `wps.cn` / `ntp.org.cn` / `bilivideo.cn` / `weixinbridge.com` / `qpic.cn` / `digicert.cn` / `ksord.com` / `biligame.com` / `wpscdn.cn` / `gitcode.com` / `biliimg.com` / `bigmodel.cn` / `i5.cn` / `jsdelivr.net` / `oceanengine.com` / `yhgfb-cn-static.com` / `kdocs.cn` / `ksosoft.com` / `servicewechat.com` / `smjcdh.top` / `weixin.com` / `ipip.net` / `ksyuncs.com` / `paypal.com` / `qwps.cn` / `tsinghua.edu.cn`）；skip-list 现有条目命中 15（`clarity.ms` ×7 / `statcounter.com` ×2 / `taboola.com` ×3 / `sitemana.com` ×1 / `etahub.com` ×1 / `cloudflareinsights.com` ×1）；manual 命中 0；伪域名 15、探针 0。
- 自检结果：`find_duplicates` 跨文件重复 **0**；intra-file 23 条全部为未跟踪 `config.yaml` 的策略组名 / DNS 配置值噪声（历史基线，非规则重复）。被编辑 6 个文件 `yaml.safe_load` 全部通过。
- Git：main 提交 → push → 同步 `0 0`（AGENTS.md 同步延后：本轮无新已裁决 manual 项，skip-list 2 条 `skip` 为广告/追踪类，AGENTS.md「已裁决结论」清单无须镜像）。

## 2026-11-01 漏网之鱼归类：昨日 10-31 日志 6 域名补录 + 2 项已裁决补录 skip-list（自动化轮）

- 数据来源：`log/clashx-meta-log/2026-10-31_18-45-55`（5 个日志文件，本轮从 `~/.config/clash.meta/logs` cp 复制）。提取去重后候选主域 31 个（域名候选 186：`match Match` 11 / `oc-cn-domain` 175），公网裸 IP 0 个；`check_coverage` 判定 covered 23 / uncovered 8（brand-anchor 0）。
- 补录明细（6 条，全部经 RDAP/DoH/HTTP 自主查证）：
  - `i4.cn` → `cn.yaml` 新增「爱思助手 / StartCom 证书端点」组：爱思助手官网，首页 title 实证「爱思助手官网-安全好用的苹果设备管理软件」+ 进程 `i4Tools` 直接证据（oc 类，App 更新/分发端点 `d-updater.` / `url.` / `app4.` 等高频命中）。
  - `i5.cn` → 同组：爱思系兄弟域，`www.i5.cn` title「爱思商城」+ `usercenter.i5.cn`（爱思账号中心，i4Tools 进程访问）双证。
  - `crlocsp.cn` → 同组：StartCom CA 的 CRL/OCSP 证书校验端点，DoH NS 实证 `ns1-5.startcomca.net`；`trustd`（macOS 证书校验）进程 1 次命中 `crt.crlocsp.cn`。
  - `bilibilitoy.com` → `bilibili.yaml`「游戏 / 关联域」组：`www.bilibilitoy.com` 首页 title「出错啦! - bilibili.com」实证平台为 B 站（判据 5 品牌字面在域内 + bilibili.yaml 已落盘；同组已有 biligame/biliapi/biliimg bili* 命名族先例）。
  - `crates.io` → `direct.yaml`「开发者服务」组：Rust 官方 crate 仓库 CDN `static.crates.io`，进程 `cargo` 直接证据 + 同组已收录 `rust-lang.org` 生态先例。
  - `3u-tools.com` → `proxy.yaml`「工具 / 软件 / 开发」组：3uTools 工具官网国际站（mm 类，firefox 高频访问），RDAP registrar NameCheap + NS `NS1-2.BEGET.COM/.PRO`（俄罗斯主机商）海外托管实证，直连 HTTPS 握手失败（curl code 35）。
- skip-list 追加 2 条 `skip`：`nunlocker.com`（无主端点：NameCheap 注册 + Cloudflare NS + 首页仅 CF 挑战页无内容 + firefox 进程无产品指向，同 antpeak/hibchr/zorvian 特征，不归类）；`advolve.io`（**2026-10-31 轮已裁决**广告/追踪类不落盘——Carty Nexus Inc. 程序化广告平台、`cm-mx.` 转化跟踪端点，上轮遗漏 skip-list 致本轮重复出现，本轮补录闭环）。
- 未收录及原因：无其他未覆盖项。
- 待人工确认：无新增，`issues-domain.md` 维持 0 项。
- 整批跳过：COVERED 23 个主域（`bilibili.com` / `hdslb.com` / `bilivideo.com` / `bilivideo.cn` / `biliapi.com` / `biliimg.com` / `baidu.com` / `mountaintoys.cn` / `ntp.org.cn` / `digicert.cn` / `rdap.org` / `verisign.com` / `identitydigital.services` / `publicinterestregistry.org` / `dns.pub` / `dnspod.cn` / `clink.cn` / `deephire.cn` / `feelgood.cn` / `rzzx.com.cn` / `icfcdn.com` / `beschannels.com` / `rust-lang.org`）；skip-list 现有条目命中 0、manual 命中 0、伪域名/探针 0。
- 自检结果：`find_duplicates` 跨文件重复 **0**；intra-file 23 条全部为未跟踪 `config.yaml` 的策略组名 / DNS 配置值噪声（历史基线，非规则重复）。被编辑 4 个文件 `yaml.safe_load` 全部通过（cn 52 / bilibili 16 / direct 247 / proxy 888 条 payload）；本轮新增 6 域名 `check_coverage` 复核 6 COVERED / 0 UNCOVERED。
- Git：main 提交（cn.yaml / bilibili.yaml / direct.yaml / proxy.yaml / skip-list.txt / DUPLICATES.md / duplicates.json / 本 changelog / 当日 memory）→ push → 同步 `0 0`。

## 2026-10-31 漏网之鱼归类：补齐 10-28/10-29 存量日志 20 域名，历史挂起项 volceapplog.com 定案（自动化轮）

- 数据来源：`log/clashx-meta-log/` 下 `2026-10-28_09-18-32`（5 个日志文件）、`2026-10-29_09-45-53`（5 个）、`2026-10-30_09-33-22`（6 个）。前两者是 10-29 / 10-30 两轮 cron 未归档的存量（`git log` 无对应补漏提交、changelog 无记录，确认未处理），按 skill 第 1 节纳入本轮提取；昨日（10-30）日志为主任务。
- 提取量：三目录合并去重后候选主域 79 个（10-28 目录 222 域名候选 / 10-29 目录 113 / 10-30 目录 1），公网裸 IP 0 个；`check_coverage` 判定 covered 55 / uncovered 23（brand-anchor 9）。
- **昨日主任务零新增**：唯一候选 `wx.qlogo.cn`（oc×2，WeChat）主域 `qlogo.cn` 已由 `wechat.yaml:10` 覆盖。
- 补录明细（20 项，全部来自 10-28 / 10-29 存量日志的 uncovered 项）：
  - `identity.tencent.com` → `tencent.yaml`「腾讯账号 / 内部办公」组 `DOMAIN,identity.tencent.com`（判据 6 精确子域安全区，同组已有 `api.account.tencent.com`）
  - `bcebos.com` → `baidu.yaml` 新增「百度智能云 BOS 对象存储 CDN」注释组（判据 4 命名族 `bdimg`/`bdstatic`/`bcebos` 同百度 CDN 族；10-28 日志 `baikebcs.cdn.bcebos.com` / `bkimg.cdn.bcebos.com`）
  - `vsassets.io` → `microsoft.yaml`「开发者 / VS / MSDN」组（VS Marketplace CDN，`ms-azuretools.gallery.vsassets.io` / `gallerycdn.vsassets.io`）
  - `volceapplog.com` → `bytedance.yaml`「火山引擎 / 基础设施」组（**RDAP NS 全为 `NS-MOBILE/NS-TELECOM/NS-UNICOM/NS1/NS2.BYTEDNS.COM`，字节自有权威 DNS 硬锚点** + `volce-` 火山命名族；10-11 轮起挂起的待人工项本轮定案闭环）
  - `sohu.com` + `sohucs.com` → `direct.yaml`「国内站点 / 社区」组（RDAP NS11–16.SOHU.COM 自有 NS = 搜狐官方门户；与既有 `sohuno.com` 同组）
  - `itc.cn` → `cn.yaml`「厂商官网 / 其他国内站点」（DoH NS `sohu.com` + SOA `dnsadmin.sohu-inc.com` → 搜狐图片 CDN；`.cn` 按 2026-10-28 拆分结构归 cn.yaml）
  - `dns.pub` → `direct.yaml`「公共 DNS / DoH」组（DoH NS `dnsv5.com` = DNSPod 企业 DNS；首页 title = DNSPod 烟台帝思普；与同组 `doh.pub` 同系）
  - `dnspod.cn` → `cn.yaml`「开发者工具 / 网络查询」组（DNSPod 服务商官网/支持站 `support.` / `www.`）
  - `ruijie.com.cn` → `cn.yaml` 厂商官网组（锐捷网络 `image.` / `utest.` / `sentinel.` / `web-e-gw.`）
  - `clink.cn` → `cn.yaml` 厂商官网组（DoH NS `dnsv4.com` DNSPod 企业版、SOA `enterprise2dnsadmin.dnspod.com`；`webchat-bj.` / `webchat-api-bj.` 客服前端）
  - `deephire.cn` → `cn.yaml` 厂商官网组（DoH NS `hichina`；title「职决」，招聘产品）
  - `feelgood.cn` → `cn.yaml` 厂商官网组（DoH NS `alidns`；title「FeelGood平台」）
  - `rzzx.com.cn` → `cn.yaml` 厂商官网组（DoH NS `alidns`；title「证件数码相片质量检测中心」）
  - `linkflowtech.com` → `direct.yaml`「国内平台 / CDN 杂项」组（RDAP NS ALIDNS + 阿里云注册国内实证；Linkflow 领客 CDP，`cdp.` / `sdk.`）
  - `beschannels.com` → `direct.yaml` 同组（RDAP NS ALIDNS；title「致趣百川 B2B 营销云」）
  - `ipwho.is` → `proxy.yaml`「网络检测工具」组（IP 归属查询 API，与同组 `ip-api.com` 同类；mm×33 进程 python3.13/curl = 10-29 节点诊断脚本）
  - `httpbin.org` → `proxy.yaml` 新增「海外工具 / CDN」组（AWS Route53 NS 托管 HTTP 调试端点，`cc-switch`×2）
  - `fastly-masque.net` → 同新增组（RDAP NS `NS1-4.FASTLY-MASQUE.NET` 自有 NS = Fastly 官方 MASQUE 端点；`us.m1.fastly-masque.net` firefox×595）
  - `icfcdn.com` → 同新增组（RDAP NS `flyingcroc.net` 海外 CDN、registrar SRSPlus，首页 403 无国内证据；`imagetransform.icfcdn.com`×12）
- 未收录及原因：`hotjar.com`（Hotjar 行为分析，广告/追踪类整批不落盘）；`advolve.io`（首页 title「Carty」，检索确认 Carty Nexus Inc. 程序化广告平台，`cm-mx.` 为转化跟踪，广告/追踪类不落盘）；`api.githu`（WorkBuddy AI Helper 截断伪域名 `api.github.com`，无有效 TLD，已追加 skip-list `skip`，同 `codeload.gith` / `raw.github` 先例）。
- 待人工确认：无新增；历史挂起项 `volceapplog.com` 本轮由 RDAP NS 取证定案落盘（issues-domain.md 维持 0 项）。
- 整批跳过：COVERED 55 个主域（`bilibili.com` / `hdslb.com` / `zhihu.com` / `zhipin.com` / `baidu.com` / `zhimg.com` / `ipip.net` / `digicert.cn` / `verisign.com` / `rdap.org` / `ntp.org.cn` / `mountaintoys.cn` / `111666.best` 等）；skip-list 命中 41 条（10-28 目录 37 + 10-29 目录 4）；伪域名过滤 3 条（10-29 目录）。
- 自检结果：`find_duplicates` 跨文件重复 **0**（历史基线 `settings.crashlytics.com` 已于 10-28 消除），intra-file 23 条全部为未跟踪 `config.yaml` 的策略组名 / DNS 配置值噪声，非规则重复；7 个被编辑文件 `yaml.safe_load` 全部通过（tencent 28 / baidu 4 / microsoft 74 / bytedance 32 / direct 246 / proxy 887 / cn 49 条 payload）；21 个域（含 `qlogo.cn`）`check_coverage` 复核 21 COVERED / 0 UNCOVERED。
- Git：main 提交（7 个 yaml + skip-list + DUPLICATES.md + duplicates.json + 本 changelog + 当日 memory）→ push → 同步 `0 0`。

## 2026-10-28 lan.yaml 入库：内网直连独立成 provider（交互轮）

- **背景**：上一轮把 `direct.yaml` 的「lan 默认直连」组 20 条移除并随 `f44b6a2` 发布，但 `lan.yaml` 未入库，导致只引用 `direct.yaml` 的 CDN 使用者会丢内网直连（上一轮 changelog 已标注该风险）。本轮按用户要求把 `lan.yaml` 纳入仓库并在 README 规则表补条目，风险消除。
- **文件内容**（38 条，自包含可直接作为独立 provider）：本地回环与主机名 2（localhost / localdomain）、mDNS `.local` 1、内网私有后缀 8（lan / home / home.arpa / internal / intranet / private / corp / kwrt）、反向解析域 2（in-addr.arpa / ip6.arpa）、路由器与网关管理页 9（router.asus.com、routerlogin.net/.com、orbilogin.com、linksyssmartwifi.com、tplogin.cn、miwifi.com、melogin.cn、tendawifi.com）、IPv4 私有保留段 10、IPv6 私有保留段 6，IP 规则均带 `no-resolve`。
- **README**：规则表在 `hk-broker.yaml` 与 `line.yaml` 之间新增 `lan.yaml` 行，注明「建议与 direct.yaml 一起引用」。
- **校验**：`yaml.safe_load` 通过，payload 38 条；与全库业务文件无重复规则（此前 direct.yaml 的 lan 组已移除，重叠归零）。
- Git：main 提交（`lan.yaml` 新增 + README + AGENTS.md 前轮文案改动 + 本 changelog）→ push → 同步 `0 0`。

## 2026-10-28 域名分类质量优化：归位清理 / 分组重构 / proxy 大组拆分 / .cn 独立成文件（交互轮）

- **背景**：全库体检（`yaml-audit-2026-10-28.md`）发现三类问题——归属错位（大厂域落在兜底文件）、分组失真（组名与内容不符）、规则失效（被前序 rule-set 遮蔽）。用户批准 A/B/C/D 四批执行，D 只做 `.cn` 拆分。
- **A 批：零风险归位（payload 仅搬移/去重，不改语义）**
  - 迁出 proxy.yaml 12 条：`aliyuncs.com`→alibaba（阿里云 API 主域，proxy(#24) 先于 alibaba(#33) 加载会使其全站走 PROXY）、`byteplusapi.com`/`bytepluscdn.com`/`rtcplus.com`/`api.tiktokv.com`→bytedance-global、`microsofttranslator.com`/`content.office.net`→microsoft、`gstatic.cn`→google、`fb.me`/`fbcdn.net`/`fbsbx.com`→meta、`t.co`/`twimg.co`→x、`steamcontent.com`/`steamusercontent.com`→steam。
  - `api.tiktokv.com` 归并为主域 `tiktokv.com`（判据 3：同文件已有 tiktok.com，TikTok 客户端 API 全族）；`content.office.net` 被 microsoft 的 `office.net` 覆盖，直接删除不迁移。
  - direct.yaml 删 3 条死规则/冗余：`arms-retcode-sg.aliyuncs.com`（被 proxy 的 aliyuncs.com 遮蔽）、`settings.crashlytics.com`（与 google.yaml 重复，全库唯一跨文件重复）、`cm.steampowered.com`（被 `steampowered.com` 覆盖，且 Steam 统一到 steam.yaml）。
  - 格式：4 条大写域名小写化（`4everProxy.com`/`freeopenProxy.com`/`getfoxyProxy.org`/`uProxy.org`）、10 处规则行尾空格清理、direct.yaml 顶部 3 条说明由 `# === … ===` 改为普通注释（原写法被解析成 3 个空分组）。
  - **判据修正**：`DOMAIN-SUFFIX,apple` / `microsoft` / `youtube` / `google` / `goog` 经 DoH 核验均为**真实委派 TLD**（`.apple`→c.ns.apple.com、`.microsoft`→dns1.nic.microsoft、`.youtube`/`.google`/`.goog`→Google Registry），不是无效规则，体检报告原「apple.yaml:2 无效」判断作废；真正无效的是 `direct.yaml` 的 `DOMAIN-SUFFIX,smtp`（NXDOMAIN），已在 B 批删除。
- **B 批：分组重构（只动注释与顺序，payload 除冗余项外不变）**
  - direct.yaml「腾讯云-香港」134 条：组内腾讯云域名 0 条，实为历史杂项池。拆为游戏平台 11 / 影视动漫 7 / PT 下载站 17 / 小说阅读 4 / 国内站点 20 / CDN 证书 DNS 15 / 海外工具电商 31，IP 段 23 条独立成组并更名（8.208.0.0/12 起为阿里云香港段）。丢弃 4 条冗余：`smtp`（非 TLD）、`ol.epicgames.com`、`injections.adguard.org`、`jsdelivr.net`（本文件「Github 镜像站」组已收录，原 `cdn.jsdelivr.net` 同时升为主域规则）。
  - direct.yaml「字节跳动 Trae CN」10 条：仅 `bytegate-sg.byteintlapi.com` 属字节，其余 9 条（adguard.org / gh-proxy / iina / obsidian / unpkg 等）另立「开发工具 / 镜像加速」组。
  - proxy.yaml `# === USER-AGENT,WhatsApp* ===` 组头本身是规则、组内 43 条无一条 WhatsApp：拆为 Google 开发者 18 / 海外站点工具 17 / 关键词兜底 4。
  - openai.yaml、bilibili.yaml、wechat.yaml 补分组头（原为无头平铺）；meta.yaml 畸形头 `# === Meta== # ===` 修正。
- **C 批：proxy.yaml「Top blocked sites」553 条按主题拆分**（占全文件 62% 的单组）
  - 云服务/CDN/证书 37、工具/软件/开发 159、媒体/新闻/出版 141、电商/消费 14、社交/通讯 38、游戏/娱乐/音视频 36、下载/网盘/成人 34、代理/VPN/隐私 24、政府/教育/其他 70；按域名品牌与用途归类，`smtp`/`localnetwork.uop` 一类伪域归入「其他」。
- **D 批：`.cn` 域名独立成 cn.yaml**
  - direct.yaml 42 条 `.cn` 规则整体迁入新建 `cn.yaml`，按中国移动 7 / 中国电信 1 / WPS 4 / 奇虎 360 1 / 东方财富 4 / 银联 1 / 政府公共服务 8 / 教育网 1 / 国内 CDN 3 / 开发者工具查询 5 / 厂商官网其他 7 共 11 组；direct.yaml 中因此变空的 5 个整组删除（国内招聘 10-06、中国电信 10-02、教育网镜像、NTP 10-22、政府公共服务 10-28）。
  - README 规则表新增 `cn.yaml` 行。config.yaml 未接入（本机配置按需引用，留待用户决定）。
- **保留未动**：openai.yaml 的 4 条 Azure/Sentry 规则在「全量引用」时被 microsoft 遮蔽，但按需单独引用 openai.yaml 时仍生效，故保留；`origin-a.akamaihd.net`（direct）同理保留。P3 冗余子域 37 条（us-payment 13 条 paypal 子域等）未处理。
- **随本次一并入库**：direct.yaml 移除「lan 默认直连」组 20 条（前一会话已完成、未提交），内网规则改由 `lan.yaml` 承载。`lan.yaml` 已于同日后续提交入库（见上一条），只引用 `direct.yaml` 的使用者需一并引用 `lan.yaml`（本机 config.yaml 顶部另有硬编码内网 DIRECT，不受影响）。
- **校验**：44 个业务文件 `yaml.safe_load` 全部通过，共 2042 条规则；跨文件重复 0、文件内重复 0（原 1 条 `settings.crashlytics.com` 已消除）；遮蔽复查 6 条，全部为上述「按需引用仍有效」的保留项；`cn.yaml` 与原 direct.yaml 的 `.cn` 集合逐条比对 42 = 42，缺失 0、多余 0。
- Git：main 提交（proxy/direct/cn/meta/x/steam/google/microsoft/alibaba/bytedance-global/openai/bilibili/wechat + README + 本 changelog）→ push → 同步 `0 0`。

## 2026-10-28 fill-issues-domain skill 升级 v1.0.0 → v2.0.0：规范化瘦身 + automation 预审模式 + 回归用例（交互轮）

- **背景**：用户用 yao-meta-skill 升级本 skill。yao 诊断（production tier 标准）：`validate_skill` 缺 `agents/interface.yaml`；`resource_boundary_check` 失败（SKILL.md 估 1869 tokens > 1000 budget）；`governance_check` no manifest、maturity=draft/scaffold、score=10/100。用户裁定升级方向为「规范化 + 内容深化」（A+B 全做）。
- **变更明细**：
  - **SKILL.md 瘦身**（226 → 88 行；v1.0.0 → v2.0.0；frontmatter 加 `maturity: production`）：流程细则、L1–L5 证据采集、三类证据判读、批量提问规范、定案执行、三处闭环、校验、提交推送、环境坑全部下沉到 `references/`，SKILL.md 只留 frontmatter + 一句话定位 + 处理流程骨架 + 第 0 步指针 + 脚本入口 + 关键约束 + references 索引。`skill_body_tokens` 1869 → 791，`initial_load_tokens` 降至 993 < 1000 budget。
  - **新增 `references/` 四文件**：`evidence-collection.md`（L1–L5 五层证据采集 + SOA/ASN/首页标题三类证据判读）、`ruling-and-landing.md`（汇总裁决表 + 批量提问规范 + 落盘/转 skip/保留挂起三类定案执行）、`closure-and-commit.md`（第 0 步同步准备 + 三处闭环 + 快照同步 + 校验 + changelog/提交/推送 + 环境坑）、`automation-pre-ruling.md`（v2.0.0 新增 automation 预审模式 + 并发会话冲突保护 + 16 项回归用例固化）。
  - **新增 `agents/interface.yaml`**：Skill OS 2.0 接口契约（display_name / compatibility / activation / execution / trust / degradation；adapter_targets=claude+generic）。
  - **新增 `manifest.json`**：governance 元数据（maturity=production / owner / review_cadence=quarterly / skill_ir_source=reports/skill-ir.json / output_contract / rollback_boundary / input_files 标 file-backed fixture / complementary_skills=fill-domains-from-log）。`governance_score` 10 → 70/100。
  - **新增 `scripts/trigger_eval.py`**：yao-meta-skill Compact Workflow 第 5 步「route edits need trigger_eval.py」要求的路由前置关卡。默认模式跑 14 条 cases（7 should_trigger + 7 should_not_trigger），区分本 skill vs `fill-domains-from-log` vs none；`--regression` 模式重放 2026-10-28 16 项定案作为判据/口径变更后的回归基线（离线验 fixture 完整性 / `--online` 联网重跑证据采集比对锚点）；`--text` 单条路由判定。触发词覆盖「issues-domain / 待人工域名 / 挂起表 / 清理挂起 / 给挂起域名定 / 批量定 / 上次登记域名」等，否定模式覆盖「只要总结 / 翻译一下 / 头脑风暴 / 怎么用 clash / 什么是」等。
  - **新增 `reports/skill-ir.json`**：`yao skill-ir` 生成的 Skill IR 产物（maturity=production、target_count=2、resource_count=8、failures=[]）。
- **v2.0.0 新增能力（内容深化）**：
  - **automation 预审模式**：cron 轮不提问、不动表、不落盘、不写 changelog 定案段，只跑 L1–L4 生成 `reports/pre-ruling-YYYY-MM-DD.md`（gitignore）留交互轮消费；交互式会话第 0 步检测预审报告存在则跳过 L1–L4 重跑直接进第 4 步批量提问。
  - **并发会话冲突保护**：预审报告开头标注基线 commit；L1 reject 覆盖判断前后各 fetch 一次；预审报告只读不写不破坏库；交互式会话消费前 `git show HEAD:issues-domain.md` 三方对比。
  - **16 项回归用例固化**：2026-10-28 全部定案的 16 项（11 落盘 + 5 转 skip）内嵌在 `trigger_eval.py` 的 `REGRESSION_FIXTURE`，每项标注域名/裁决去向/判据/关键锚点（SOA 邮箱后缀/ASN org/首页 title keyword/共现 top），`--regression` 可复跑验证判据/口径变更后历史裁决是否仍站得住。
- **校验**：
  - `yao validate`：`validate_skill` ✅ / `lint_skill` ✅ / `governance_check` ✅（score 70，软 warning「production 推荐 80」）/ `resource_boundary_check` ✅（initial_load 993 < 1000）。
  - `yao skill-ir --validate-only`：`ok=true`、`failures=[]`、maturity=production。
  - `trigger_eval.py` 默认模式：14/14 通过（0 失败）；`--regression` 离线模式：16 项 fixture 完整。
  - 4 个脚本 `py_compile` 通过，`__pycache__` 已清理。
- **未带提交**：`direct.yaml`（前一会话剔除 lan 组的改动）、`.agents/memory/2026-10-28.md`（前一会话 lan.yaml 工作日志）——与本轮 skill 升级无关，留给前一会话或用户处理。
- Git：main 提交（SKILL.md + agents/interface.yaml + manifest.json + references/ 四文件 + scripts/trigger_eval.py + reports/skill-ir.json + 本 changelog）→ push → 同步 `0 0`。

## 2026-10-28 新建 fill-issues-domain skill：issues-domain 定案流程落地（交互轮）

- **背景**：`.agents/skills/fill-issues-domain/SKILL.md` 自 `efc502f` 引入起内容是 Unsloth 文档抓取件（12,044 行 / 136 页，非 skill，工作区已被清空为 0 字节），上轮列为待处理。本轮按用户要求重写为真正的工作流 skill，把当日 16 项定案的实操流程固化下来。
- **SKILL.md**（225 行；frontmatter：`name` / `version: v1.0.0` / `agent_created: true` / `description`）：定位为「消费 + 定案」——`fill-domains-from-log` 负责发现与登记（第 6b 节），本 skill 负责把表清零。流程 0–10：同步准备与三处一致性核对 → 建立清单 → **五层证据采集**（L1 先查 `reject.yaml` 覆盖 / L2 品牌锚点 / L3 网络查证 / L4 日志共现 / L5 兜底）→ 证据判读（SOA 邮箱、ASN、首页标题）→ 汇总裁决表（按主题分组 ≤4 组）→ 批量提问规范 → 执行定案 → 三处闭环与快照同步 → 校验 → changelog 提交推送 → 环境坑。
- **三个脚本**（每脚本一子目录一 README，均实测跑通）：
  - `scripts/probe-domains/probe_domains.py`：一次输出 SOA 邮箱 / NS / A / CNAME / RDAP / 首页标题。自测修掉三个 bug——NS 被按字符展开、SOA 权威段混进 A 记录、`000` 状态码被误判为成功。
  - `scripts/log-cooccurrence/log_cooccurrence.py`：±N 秒共现反推产品簇（`sitemana` ↔ doubleclick、三个数字域互现 ↔ 同一图床站），按后缀匹配子域，默认过滤解析器 IP。
  - `scripts/verify-landing/verify_landing.py`：落点唯一性 + reject 覆盖 + skip-list 模式 + `safe_load` 四验合一，输出 `OK/MISSING/DUP/IN-REJECT`，空文件自动跳过。用当日 16 项回归，异常项 0。
- **指针同步**：`AGENTS.md`（目录树新增 skill 条目、`issues-domain.md` 行注明「登记 / 定案」分工、已裁决结论前言改分工表述）；`issues-domain.md` 首段；`fill-domains-from-log/SKILL.md` 第 6b 节末尾加「定案执行流程另立 skill」；`MEMORY.md` 的 skill 加载失败备注补 `fill-issues-domain`。
- **校验**：skill-creator `quick_validate.py` → `Skill is valid!`；3 个脚本 `py_compile` 通过，`__pycache__` 已清理。
- **未保留历史版本**：原文件内容为误入的抓取件，无可保留价值，直接覆盖写入。
- Git：main 提交（`SKILL.md` + 3 个脚本目录 6 文件 + 4 处指针 + 本 changelog + 当日 memory 日志）→ push → 同步 `0 0`。

## 2026-10-28 issues-domain 16 项全部定案：11 项落盘、5 项转 skip（交互轮）

用户逐项裁决，`issues-domain.md` 待判定表 16 → 0，skip-list `manual` 计数 16 → 0。

### 落盘（11 项）

**bytedance.yaml**（并入「字节系 CDN / 配置」组，组头补 2026-10-28）
- `applogcdn.com`：SOA = `ns1.volc-dns.com. dnsadmin.bytedance.com.`（管理员邮箱落在 bytedance.com，硬锚点）；`lf-static.applogcdn.com` CNAME `bytedns3.com` → 华为云 `cdnhwc2.com`；日志与 `lf-package-cn.feishucdn.com`、`internal-api-lark-api.feishu.cn`、`is.snssdk.com` 同批（判据 4 命名族 + 判据 5 已有锚点文件）

**bytedance-global.yaml**（新增「BytePlus 海外性能测试平台」组）
- `byte-test.com`：`perfops.` CNAME `bplslb.com` → A `71.18.228.101`（AS396986 Bytedance Inc）、`101.47.92.142`（AS150436 BytePlus Pte. Ltd.），香港节点。原挂起理由「阿里云注册 + alidns NS 不符字节惯例」被 IP 归属证伪——注册商不构成判据，ASN/端点实证优先

**proxy-ai.yaml**（新增 PixPix 组）
- `pixpix.com`：官网标题「PixPix — AI Product Image & Video Generator for E-commerce」，Cloudflare 前置（104.21/172.67），资源域 `storage.pixpix.media` 走阿里云 OSS `x-oss-process`

**proxy.yaml**（新增「漏网之鱼（2026-10-28 补录）海外杂项」组，8 项）
- `123169.xyz`（api.）、`111666.best`（i.）、`999831.xyz`（cf.）：三者互现，且与 `ipv6.icanhazip.com` / `dnscheck.tools` / `ipinfo.io` 同批；`111666.best` 首页标题「16图床，永久免费，无需登录的图床」，`i.` 为其图片域（302 由 Cloudflare 返回）
- `yjz.hk`：「歸去如風」粤语技术博客（Nginx QUIC / DNSPod / 华为云 DNS 教程），Cloudflare A 记录 + vanitydns NS
- `tsight.io`：TrueSight「High-Fidelity SERP Intelligence」，WorkBuddy Helper 进程调用，与 `www.workbuddy.cn`、`galileotelemetry.tencent.com` 同批
- `ns1pcdn.net`：随机子域多租户 CDN（`9y49n2-m.` / `5bav82-m.` 等 5 个），NS1 + CSC 企业注册，与 dnscheck / ipleak 检测同批
- `freloop.com`：NameCheap 2025-05 注册 + Cloudflare NS，首页 body 为空
- `checktrustworthiness.com`：`global-iuni.` CNAME AWS US-East ALB，与 `cnlogs.umeng.com`、`ali-stats.jpush.cn`、`yupaowang.com` 同批

用户同时裁定口径变更：**无国内实证的海外杂项统一归 `proxy.yaml`，不再逐项挂起**（取代 2026-10-22 裁定的「继续挂起」分支），已同步 AGENTS.md 判据与 MEMORY.md 快照。

### 转 skip（5 项）

- `featureassets.org`：`reject.yaml` L50446 `DOMAIN-SUFFIX` 已收录（Statsig 特征开关/追踪域）。`reject` 是 `rules` 首条（`RULE-SET,reject,REJECT`），优先级最高，再补录无意义
- `wdfl.co`：`reject.yaml` L162770 `DOMAIN-SUFFIX` 已收录，同上
- `nsvcs.net`：`reject.yaml` L68267 已有精确主机 `ingesteer.services-prod.nsvcs.net`，父域无其他端点
- `mdoelscope.ai`：仿冒域（`modelscope.ai` 字母转位），无 A 记录，30 次命中全在 firefox + 沉浸式翻译同批，用户确认转 skip
- `sitemana.com`：`p.sitemana.com` 与 `doubleclick` / `googlesyndication` / `statcounter` / `clarity.ms` 同批（Chrome，39 次），官网自称「Your conversion catalyst」，按广告追踪类整批不落盘

### 校验

- 4 个改动 yaml `yaml.safe_load` 通过：bytedance 31 / bytedance-global 9 / proxy-ai 39 / proxy 898 条
- 11 项落点唯一性脚本核验：每项恰好命中 1 个业务文件、0 个命中 `reject.yaml`（无覆盖冲突）
- skip-list `grep -c manual:` 实测 0；`issues-domain.md` 表头计数 0
- 附带发现（未处理）：`.agents/skills/fill-issues-domain/SKILL.md` 仍是 `efc502f` 引入的 Unsloth 文档抓取件，工作区已被清空为 0 字节，本轮未纳入提交，待用户决定删除或重写

Git：main 提交（4 个 yaml + `issues-domain.md` + `skip-list.txt` + `AGENTS.md` + `MEMORY.md` + 本 changelog + 当日 memory 日志）→ push → 同步 `0 0`。

## 2026-10-28 AGENTS.md 重构：剔除冗余约束、GIT 细则并入、目录结构更新（交互轮）

- **精简**：260 → 220 行。删 §3 followups（`followups/` 目录已删，`SPEC/FOLLOWUPS.md` 通篇为 `~/career` 仓库内容）、`cv_jd` 存档整条（指向不存在的 `SPEC/CV-JD-ARCHIVE.md`，本仓库无 `jd/`）、`.gitignore` 全文快照（已漂移：文件里新增的 `tmp/` 快照没有）、13 项挂起清单（改为指向 `issues-domain.md` 表，避免三处同步）。
- **失效引用修复**：`见 Git 工作流` → 「git 操作」节；`按 Git 工作流第 1、3 步` → 改指该节（原文指向的编号步骤并不存在）；`§13 git` 改名「git 操作」（§3/§6 删除后编号孤立）。删除空话「review 通过后」（仓库无 review 流程定义）。
- **GIT 细则并入**（原 `SPEC/GIT.md`，用户指示回收进 AGENTS.md）：四小节——红线禁令（批量暂存 / 已 push 禁 amend-rebase / 禁 force push / 破坏性命令先确认 / commit 必带 `-m`）、暂存与提交（精确 add、`diff --cached` 过目、`git rm`、定时更新特例、含中文空格路径加引号、少用 stash 及同步用法）、移动改名删除（`git mv` 只暂存改名需补 `add`、macOS 大小写不敏感）、推送冲突配置（立即 push + `0 0` 校验、被拒 `fetch`+`rebase`、`reject.yaml` 冲突 `checkout --theirs`、改 `.gitignore` 前比对全局）。**剔除 career 专属内容**：`<!-- scope: ~/career/ -->` 头、「个人求职资料仓库」定位、`jd/` `cv/` 专属引号条（改通用「含中文或空格路径加引号」）。AGENTS.md 现已零 SPEC 引用。
- **压缩下沉**：日志差集纪律 10 行 → 4 条硬禁令 + SKILL.md 第 1/2b/12 节指针（原文「只处理昨天」一段内说三遍）；changelog 编写约束 36 行 → 9 个必写要素骨架 + SKILL.md 第 10 节指针留统计口径细节。
- **去数字化**：`proxy.yaml:790`（实为 794）、`direct.yaml 44–177 行 133 条`（组头实为 45 行，MEMORY.md 记 44–179/134 条）→ 改按内容定位，避免行号漂移。
- **口径修正**：SPEC 排他条款原「禁止在 SPEC/ 之外创建任何约束性文件」与 `SKILL.md` 存在冲突 → 已随该节删除；`openclash-log/` 标注为历史遗留空目录（oc 命中实际来自 clashx-meta 日志）。
- **目录结构更新**：补 `.gitignore` 行；`archive/` 标注为唯一归档位置；`tmp/` 标注为草稿目录；`openclash-log/` 加历史遗留说明。
- **发现待处理**：`.agents/skills/fill-issues-domain/`（`efc502f` 引入）内容为 Unsloth 文档抓取件（12,044 行 / 136 页 / 804K，全文 0 次提及 `issues-domain`，`__tests__` 与 `archive` 均空），非 skill，目录树未收录，待用户决定删除。
- Git：main 提交（`AGENTS.md` + 本 changelog + 当日 memory 日志）→ push → 同步 `0 0`。

## 2026-10-28 归档目录改名：log/.archive → log/archive，确立为唯一归档位置（交互轮）

- **变更**：`mv log/.archive log/archive`（15 个已处理日志文件夹完整搬迁，项数与内容不变）；用户裁定 `log/archive/` 为归档目录的唯一位置。
- **理由**：① 与处理源 `log/clashx-meta-log/` 同级而非嵌套其中，避免差集扫描把归档物当成待处理日志；② 去掉 `.` 前缀，不再是隐藏目录，便于人工核对归档批次。
- **文档同步**（活引用 12 处，历史记录不改）：`SKILL.md` 8 处（front-matter description / 流程图第 12 步 / 第 2b 节照常归档 / 第 12 节 mkdir+mv 命令 / 同级说明 / 归档记录要求 / 硬性约束）；`AGENTS.md` 2 处（目录树、日志差集纪律）；`MEMORY.md` 2 处（日志差集纪律、issues-domain 实证来源）。
- **gitignore**：`log/` 规则覆盖 `log/archive/`，`git check-ignore` 实测目录与内部文件夹均命中，不入库。
- **未处理（待用户决定）**：遗留 `log/clashx-meta-log/.archive/`（26 个旧档案、286M、截止 `2026-10-16_19-43-14`）仍在原处，未合并未删除——上轮建议的合并方案未执行，且与 `log/archive/` 存在同名文件夹 `2026-10-04_10-20-36`（两份不同副本）待定去留。
- Git：main 提交（`SKILL.md` + 本 changelog + `MEMORY.md` + 当日 memory 日志）→ push → 同步 `0 0`；`AGENTS.md` 改动并入用户未提交重组。

## 2026-10-28 删除 skill 旧版归档 archive/fill-domains-from-log-v2.8.0（交互轮）

- **变更**：删除 `.agents/skills/fill-domains-from-log/archive/fill-domains-from-log-v2.8.0/` 下 4 个文件（SKILL.md 402 行、README.md、extract_match_domains.py、skip-list.txt），用户裁定旧版归档不再保留。
- **过程说明**：这 4 个文件在 21:29 前后已从磁盘消失（用户并行清理，本轮 git 操作未触及，前序提交 `5d8e170` 仅含 4 个文件），本轮把删除动作正式落库。全库 `find` 核实无迁移去向、`v2.8.0` 字样零命中。
- **影响面**：现行 workflow 为 `.agents/skills/fill-domains-from-log/SKILL.md`，归档副本无任何引用方（脚本、skill、AGENTS.md 均不指向它），删除无功能影响。
- Git：main 提交（4 个删除 + 本 changelog 条目 + 当日 memory 日志）→ push → 同步 `0 0`。

## 2026-10-28 粗判草稿目录迁移：log/.work → 仓库根 tmp/（交互轮）

- **变更**：skill 运行期粗判草稿目录由 `log/.work/` 迁移到仓库根 `tmp/`（用户指示）。原目录为空（上轮已消费清理），`mkdir tmp` + `rmdir log/.work`，无内容搬迁。
- **`.gitignore`**：新增 `tmp/`（第 8 行，紧随 `log/`）；`git check-ignore -v` 实测目录自身与内部文件均命中，草稿不会入库。
- **SKILL.md 同步 5 处**（`.agents/skills/fill-domains-from-log/SKILL.md`）：第 4 步粗判表落盘路径、流程图第 4/11 步、第 6 节代理不可用降级、第 11 节清理命令 `rm -f tmp/*.md`。归档旧版 `archive/fill-domains-from-log-v2.8.0/SKILL.md` 保持原样（历史存档不改）。
- **AGENTS.md 同步**（工作区未提交改动，随用户重组提交）：目录树 `log/.work/` 行移除，根级新增 `tmp/` 条目。
- **无关引用核查**：全库 grep 确认无 Python/shell 脚本引用该目录，仅 skill 文档约定；`tmp/` 无既有同名冲突。
- Git：main 提交（`.gitignore` + SKILL.md + 本 changelog + 当日 memory 日志）→ push → 同步 `0 0`。

## 2026-10-28 移除 CLAUDE.md 符号链接（交互轮）

- **变更**：删除仓库根 `CLAUDE.md`（原为指向 `AGENTS.md` 的符号链接，120000 模式跟踪；用户 2026-10-28 裁定不再需要，Claude 系客户端可直接读 `AGENTS.md`）。
- **联动对齐**（AGENTS.md 工作区未提交改动，随重组提交入库）：目录结构树移除 `CLAUDE.md` 行；「已纳入 git 跟踪」注更新为移除后口径。
- **背景**：2026-10-28 21:19 交互轮处理本地/远程双向分歧（本地 `update` vs 远程 Actions auto-merge reject）时发现工作区已删该文件，本轮把删除动作正式落库。
- Git：main 单文件提交（`CLAUDE.md` 删除 + 本 changelog 条目 + 当日 memory 日志）→ push → 同步 `0 0`。

## 2026-10-28 漏网之鱼归类：8 个 .cn 政府/公共服务域名补录 direct.yaml（automation 轮）

- **数据来源**：`log/clashx-meta-log/2026-10-27_10-14-04`（cp 只读复制自 `~/.config/clash.meta/logs/` 昨日唯一文件夹，6 个日志文件约 12.5M；`log/clashx-meta-log/` 无上轮遗留存量，cp 前确认目标侧无同名防套娃）。
- **提取量**（结构化脚本，过滤伪域名 2、探针 0、私有 IP 0）：候选 222（`match Match` 6 / `oc-cn-domain` 216），归并主域 44、公网裸 IP 4（8.8.8.8/1.1.1.1/1.0.0.1/8.8.4.4 均已覆盖于 dns.yaml/google.yaml/proxy.yaml）；skip-list 命中 `skip` 11 行（4 主域）、`manual` 5 行（5 主域均已登记 issues-domain.md 表）。
- **查重**：44 主域 + 4 IP 全走 stdin 喂 `check_coverage.py` → COVERED 39 / UNCOVERED 8（BRAND-ANCHOR 0）；8 未覆盖主域全部为 `.cn` 域名，按用户 2026-10-22 裁定「`.cn` 域名全部归 `direct.yaml`」直接归类，无需 RDAP 查询。
- **补录明细**（8 域、1 文件、1 个新分组，依据逐条留痕）：
  - **`direct.yaml` 新组「国内政府 / 公共服务（2026-10-28 漏网之鱼补录）」8 域**：
    - `sz.gov.cn`（深圳市政府，子域 zjj.sz.gov.cn(25)/auth/fgw/mzj/www，firefox 访问；.cn 裁定）
    - `gd.gov.cn`（广东省政府，子域 tyrz/statistics/app/service，firefox；.cn 裁定）
    - `szns.gov.cn`（深圳南山区政府，www 子域(7)，firefox；.cn 裁定）
    - `gdzwfw.gov.cn`（广东政务服务网，子域 www/static/xtbg，firefox；.cn 裁定）
    - `conac.cn`（中央机构编制委员会办公室，dcs 子域(2)，firefox；.cn 裁定）
    - `govwza.cn`（政务服务 WZA 平台，service 子域(2)，firefox；.cn 裁定）
    - `www.gov.cn`（中央政府门户，zfwzgl.www.gov.cn 子域(2)，firefox；.cn 裁定；gov.cn 为特殊二级 TLD，www.gov.cn 为可注册三级域）
    - `trs.cn`（拓尔思信息技术，ta 子域(1)，firefox；.cn 裁定）
- **未收录及原因**：无新无法判定项；无广告/追踪类新发现。
- **整批跳过**（COVERED 35 + skip-list `skip` 4 主域）：
  - COVERED 35（规则集先于本地 yaml 匹配不代表规则缺失）：hdslb.com、bilibili.com、bilivideo.com、bilivideo.cn、mountaintoys.cn、qpic.cn、weixinbridge.com、qlogo.cn、wps.cn、ntp.org.cn、digicert.cn、ksord.com、biligame.com、wpscdn.cn、baidu.com、jsdelivr.net、ipip.net、qwps.cn、zhipin.com、bdimg.com、biliimg.com、ksosoft.com、127.net、binance.info、cloudflare-cn.com、crunchyroll.com、crypto.com、ip.cn、ip138.com、itdog.cn、ksyun.com、ksyuncs.com、qualcomm.cn、servicewechat.com、wise.com。
  - skip-list `skip` 命中 11 行（4 主域）：clarity.ms（j/www/o/c/scripts 5 变体共 44 次，reject 上游已收录）、statcounter.com（c/www 2 变体共 18 次，广告/追踪类）、taboola.com（cdn/trc-events/trc 3 变体共 16 次，广告/追踪类）、cloudflareinsights.com（1 次，reject 上游）。
- **待人工确认**（manual-review 5 行照抄，均已在 skip-list `manual` + `issues-domain.md` 表中不重复登记）：`sitemana.com`（p.sitemana.com mm 10 次 Google Chrome Helper，#9）、`byte-test.com`（perfops. oc 2 次 firefox，#13）、`featureassets.org`（mm 1 次 firefox，#12）、`nsvcs.net`（ingesteer.services-prod. mm 1 次 firefox，#8）、`pixpix.com`（mm 1 次 firefox，#11）。
- **自检结果**：`find_duplicates.py` 业务文件间重复保持基线（68 跨文件来自 `followups/` 归档目录 + 26 文件内来自 `config.yaml` 策略组名噪声），**本次新引入 0**——8 个新域名在 DUPLICATES.md 中 0 出现（DUPLICATES.md 与 HEAD 一致）；`duplicates.json` +24 行（8 域作为 direct.yaml 新规则入解析数据，非重复）。`yaml.safe_load` direct.yaml 通过（payload 310，较上轮 302 +8 吻合）。
- **skip-list**：本轮无新增/移除项。
- **AGENTS.md 同步延后**：本轮 skip-list 无新增项，AGENTS.md「已裁决结论」清单无待同步内容。
- Git：main 提交 `<hash>` → push → 同步 `0 0`（hash 回填按既有纪律顺延下轮）。

## 2026-10-27 漏网之鱼归类：jsdelivr.com + rust-lang.org 2 域补录 direct.yaml（automation 轮）

- **数据来源**：`log/clashx-meta-log/2026-10-26_09-23-00`（4.0M）+ `log/clashx-meta-log/2026-10-26_22-22-17`（828K），均 cp 只读复制自 `~/.config/clash.meta/logs/` 昨日两个文件夹；`log/clashx-meta-log/` 无上轮遗留存量，cp 前确认目标侧无同名防套娃。
- **提取量**：8 个日志文件，候选域名 198 个（`match Match` 22 个、`oc-cn-domain` 176 个）；归并主域后 48 个（oc-cn-domain 43 + match Match 5）；裸 IP 3 个（1.1.1.1、8.8.8.8、8.8.4.4 均已覆盖于 dns.yaml/google.yaml/proxy.yaml）；skip-list 命中 15 个、manual-review 3 个、伪域名过滤 25 个。
- **补录明细**：
  - `DOMAIN-SUFFIX,jsdelivr.com` → `direct.yaml`「Github 镜像站」分组（line 21）：BRAND-ANCHOR 判据1，库内已有 `cdn.jsdelivr.net`（direct.yaml:21）+ `jsdelivr.net`（direct.yaml:95）同标签 TLD 变体，标签逐字符相同，零歧义补录。命中子域 `data.jsdelivr.com`（18 次，WorkBuddy AI Helper 14 + curl 4）。
  - `DOMAIN-SUFFIX,rust-lang.org` → `direct.yaml`「开发者服务」分组（line 315）：rustup-init 进程（10 次）访问 `static.rust-lang.org`，Rust 官方工具链下载站，国内可直连的开发者服务。无锚点但进程名 + 域名语义双佐证。
- **未收录及原因**：
  - 广告/追踪类整批不落盘（10 个，Chrome 进程，AGENTS.md 整批不落盘纪律，新增 skip-list `skip`）：`adsrvr.org`（The Trade Desk）、`dotomi.com`（Connexity）、`tribalfusion.com`（Exponential）、`360yield.com`（360 DSP）、`adkernel.com`（AdKernel）、`bidswitch.net`（广告交换）、`blismedia.com`（Blis）、`inmobi.com`（InMobi）、`pacvue.com`（PacVue 电商广告）、`quantserve.com`（Quantcast）。
  - 截断伪域名（6 个，WorkBuddy AI Helper 截断主机名无有效 TLD，新增 skip-list `skip`）：`codeload.gith`（← codeload.github.com）、`data.jsd`/`data.jsde`/`data.jsdelivr.c`（← data.jsdelivr.com）、`cdn.jsdelivr.ne`（← cdn.jsdelivr.net）、`raw.github`（← raw.githubusercontent.com）。
  - BRAND-ANCHOR 误命中：`jsdelivr.c`、`jsdelivr.ne` 为截断伪域名，check_coverage 因标签字面匹配误报 BRAND-ANCHOR，实际无有效 TLD，已按截断伪域名处理。
- **整批跳过**：
  - COVERED 30 个（规则集先于本地 yaml 匹配不代表规则缺失）：hdslb.com、bilibili.com、bilivideo.com、bilivideo.cn、wps.cn、wpscdn.cn、ksord.com、mountaintoys.cn、kdocs.cn、ksyuncs.com、ksyun.com、ksosoft.com、qwps.cn、docer.com、weixinbridge.com、weixin.com、qlogo.cn、qpic.cn、biliimg.com、biligame.com、digicert.cn、mozilla.com、ntp.org.cn、oceanengine.com、zhipin.com、aikobo.cn、baidu.com、ipip.net、servicewechat.com、jsdelivr.net。
  - skip-list 命中 15 个：clarity.ms（www/j/g/scripts/c 5 变体，reject 上游已收录）、statcounter.com（c/www 2，广告/追踪类）、taboola.com（cdn/trc-events/trc 3，广告/追踪类）、appier.net、rfihub.com、pangle-ads.com、criteo.com、onetag-sys.com 各 1（广告/追踪类）。
- **待人工确认**：manual-review 3 个（均在 skip-list `manual`，skip-list 2026-10-20 起挂起）：
  - `sitemana.com`（mm 10 次，Google Chrome Helper，疑似广告验证但证据不足 CloudFront + 无品牌指向）
  - `featureassets.org`（mm 2 次，firefox，MarkMonitor 企业域无品牌指向，疑似追踪）
  - `nsvcs.net`（`ingesteer.services-prod.nsvcs.net`，mm 2 次，firefox，AWS NS 无品牌指向遥测摄入端点）
- **自检结果**：`find_duplicates.py` 跨文件重复 68 项（全部来自 `followups/` 归档目录与主规则文件重复，预存基线，非本次引入）、文件内重复 26 项（config.yaml 配置噪声 22 + followups 归档 4）；本次新引入 0 项重复。`direct.yaml` `yaml.safe_load` 校验通过，payload 302 条。skip-list 新增 16 项（10 广告/追踪 `skip` + 6 截断伪域名 `skip`）。
- **Git**：main 提交（hash 见下）已推送，同步 0 0。

## 2026-10-26 漏网之鱼归类：yupao.com 1 域补录 direct.yaml（automation 轮）

- **数据来源**：`log/clashx-meta-log/2026-10-25_08-40-46`（cp 只读复制自 `~/.config/clash.meta/logs/` 昨日唯一文件夹，4 个日志文件；`log/clashx-meta-log/` 无上轮遗留存量，cp 前确认目标侧无同名防套娃）。
- **提取量**（结构化脚本，过滤伪域名 3、探针 0、私有 IP 0）：候选 173（`match Match` 7 / `oc-cn-domain` 166），归并主域 30、公网裸 IP 0；skip-list 命中 `skip` 1 行（1 主域 `etahub.com` reject 上游）、`manual` 3 行（3 主域均已登记 issues-domain.md 表）。
- **查重**：30 主域全走 stdin 喂 `check_coverage.py` → COVERED 29 / UNCOVERED 1（BRAND-ANCHOR 0）；唯一未覆盖 `yupao.com`。
- **补录明细**（1 域、1 文件、既有组追加，依据留痕）：
  - **`direct.yaml` 既有「国内平台 / CDN 杂项」组追加 1 域**：`yupao.com`（玉拍文玩平台主域；2026-10-25 轮 changelog 已记录 `yupaowang.com` HTTP 301 重定向 yupao.com + DoH NS alidns + 阿里云北京 IP 确认国内；判据 2 同厂商兄弟域 + 文件内既有成组约定；`oc-cn-domain` 命中确认 CN 直连可达）。
- **未收录及原因**：无新无法判定项；3 个 manual-review 命中（`checktrustworthiness.com` / `featureassets.org` / `nsvcs.net`）均已在 skip-list `manual` + issues-domain.md 表中，不重复登记。
- **整批跳过**（skip-list `skip` 命中 1 行审计照抄）：`etahub.com`（4 次 firefox，reject 上游已收录）。
- **待人工确认**（manual-review 3 行照抄，均已在 issues-domain.md 表中不重复登记）：`checktrustworthiness.com`（global-iuni.×2 curl，#16）、`featureassets.org`（×2 firefox，已挂起）、`nsvcs.net`（ingesteer.services-prod.×1 firefox，已挂起）。
- **自检结果**：`find_duplicates.py` 业务文件间重复保持基线 1 条（`settings.crashlytics.com` direct/google），**本次新引入 0**——`yupao.com` 在 DUPLICATES.md 中 0 出现（DUPLICATES.md 与 HEAD 一致）；`duplicates.json` +3 行（`yupao.com` 作为 direct.yaml 新规则入解析数据，非重复）。`yaml.safe_load` direct.yaml 通过（payload 300，较上轮 299 +1 吻合）；1 条新规则经 `check_coverage.py` 复核 COVERED（covered 1 / uncovered 0）。
- **skip-list**：本轮无新增/移除项。
- **AGENTS.md 同步延后**：本轮 skip-list 无新增项，AGENTS.md「已裁决结论」清单无待同步内容。
- Git：main 提交 `<hash>` → push → 同步 `0 0`（hash 回填按既有纪律顺延下轮）。

## 2026-10-25 漏网之鱼归类：国内数据/CDN 5 域、海外视频调研 3 域、网易系 1 域补录，Sigmob 广告 skip、checktrustworthiness 留人工（automation 轮）

- **数据来源**：`log/clashx-meta-log/2026-10-24_08-18-26`（cp 只读复制自 `~/.config/clash.meta/logs/` 昨日唯一文件夹，4 个日志文件；`log/clashx-meta-log/` 无上轮遗留存量，cp 前确认目标侧无同名防套娃）。
- **提取量**（结构化脚本，过滤伪域名 4、探针 0、私有 IP 0）：候选 151（`match Match` 22 / `oc-cn-domain` 129），归并主域 70、公网裸 IP 0；skip-list 命中 `skip` 10 行（6 主域）、`manual` 6 行（5 主域）。
- **查重**：70 主域全走 stdin 喂 `check_coverage.py` → COVERED 57 / UNCOVERED 12（BRAND-ANCHOR 3，均属 `163.com` 同标签 TLD 变体锚点 netease-music.yaml）。
- **补录明细**（9 域、3 文件、1 个新分组 + 2 处既有组追加，依据逐条留痕）：
  - **`direct.yaml` 既有「国内平台 / CDN 杂项」组追加 5 域**：`growingio.com`（DoH NS vip3/vip4.alidns.com 国内 + A 117.50.x 国内 IP，GrowingIO 国内用户行为分析平台，api-os 端点）、`yupaowang.com`（DoH NS alidns + A CNAME prod-mse-external-lb → 123.56/39.97 阿里云北京 + HTTP 301 重定向 yupao.com 玉拍文玩平台，国内）、`cdqlkj.cn`（`.cn` 按用户 10-22 裁定 + DoH NS alidns + A CNAME prod-mse-external-lb.yupaowang.com，与 yupaowang 同系统同款 NS）、`zgzpsjz.com`（DoH NS alidns + A 39.107.57.143 阿里云北京，staticscdn 静态 CDN 端点）、`giocdn.com`（DoH NS dns17/18.hichina.com 阿里万网国内注册 + assets 子域 CNAME giocdn.com.edgekey.net Akamai CDN，国内注册商实证）。
  - **`proxy.yaml` 新组「漏网之鱼（2026-10-25 补录）海外杂项」3 域**：`wistia.com`（Wistia 海外视频托管平台，Obsidian Helper 访问 fast/embed-ssl/distillery/pipedream 端点）、`wistia.net`（判据 1 同品牌 `wistia.com` TLD 变体，同批补录）、`qualtrics.com`（Qualtrics 海外调研/体验管理平台 SAP 收购，siteintercept 网站拦截调研端点 + zncvyyewtkgdypjbg-riotgames 哈希定制前缀，非纯广告追踪）。
  - **`netease-music.yaml` 既有「网易门户 / CDN」组追加 1 域**：`321fenx.com`（DoH NS ns1-8.nease.net + ns1-6.166.com 网易自有 + A 42.186.x 网易 IP 段，同 `127.net` 先例 2026-10-21 判据；nstool. 子域 DNS 工具端点）。
- **不补录**：`163.com`（BRAND-ANCHOR 锚点 netease-music.yaml，命中 `www.163.com` 已被 `DOMAIN,www.163.com`@netease-music.yaml:27 精确覆盖——判据 8 精确主机规则 ≠ 主域覆盖，回看命中行规则类型该命中已覆盖；2026-10-21 轮故意用精确主机而非主域，本轮不补 `DOMAIN-SUFFIX,163.com`）。
- **未收录及原因**：
  - `sigmob.cn` → 广告/追踪类整批不落盘（Sigmob 移动广告聚合平台 dc./tm. SDK 端点，DoH NS alidns 国内但属广告 SDK；先例 `mmstat.com`），skip-list `skip`。
  - `checktrustworthiness.com` → 证据不足留人工（DoH NS AWS Route53 + 主域无 A 记录 + `global-iuni.` 子域 CNAME alb-*.us-east-1.alb.aliyuncs.com AWS US-East ALB + checktrustworthiness 追踪/信誉检查语义无品牌实锤），三处留痕 skip-list `manual` + `issues-domain.md` #16 + 本段。
- **整批跳过**（skip-list `skip` 命中 10 行审计照抄）：`mmstat.com`（12，阿里妈妈统计）、`jpush.cn`（8 含 ali-stats/config/user/gd-stats 四子域，reject 上游）、`antpeak.com`（2，无主端点）、`zorvian.com`（2，无主端点）、`hibchr.com`（2 含 plus.，无主端点）、`cloudflareinsights.com`（1，reject 上游）。
- **待人工确认**（manual-review 6 行照抄，前 5 项已在 issues-domain.md 表中不重复登记）：`byte-test.com`（perfops.×6 firefox）、`pixpix.com`（×4 + www.×1 firefox）、`featureassets.org`（×2 firefox）、`nsvcs.net`（ingesteer.services-prod.×2 firefox）、`mdoelscope.ai`（×1 firefox，仿冒待用户确认转 skip）；**本轮新挂起** `checktrustworthiness.com`（global-iuni.×2，登记 #16）。
- **自检结果**：`find_duplicates.py` 业务文件间重复保持基线 1 条（`settings.crashlytics.com` direct/google），**本次新引入 0**——9 个新域名在 DUPLICATES.md 中 0 出现（DUPLICATES.md 与 HEAD 一致）；`duplicates.json` +27 行（全量数据随规则数增加）。`yaml.safe_load` 三文件通过（payload：direct 299 / proxy 890 / netease-music 27，均与上轮基线 + 本次新增数吻合）；9 条新规则经 `check_coverage.py` 复核全部 COVERED（covered 9 / uncovered 0）。
- **AGENTS.md 同步延后**：本轮 skip-list 新增 2 项（`sigmob.cn` `skip` + `checktrustworthiness.com` `manual`），AGENTS.md「已裁决结论」清单同步按纪律延后至交互式会话（automation 轮写受保护文件必被 BLOCKED）。
- Git：main 提交 `012ea5d` → push → 同步 `0 0`。

## 2026-10-24 漏网之鱼归类：金山系 5 域、智谱 AI 2 域、长桥 2 域、友盟、腾讯直播 SDK 等 16 域补录，穿山甲广告系 4 域不落盘（automation 轮）

- **数据来源**：`log/clashx-meta-log/2026-10-23_08-33-17`（cp 只读复制自 `~/.config/clash.meta/logs/` 昨日唯一文件夹，4 个日志文件；`log/clashx-meta-log/` 无上轮遗留存量，cp 前确认目标侧无同名防套娃）。
- **提取量**（结构化脚本，过滤伪域名 14、探针 0、私有 IP 0）：候选 247（`match Match` 4 / `oc-cn-domain` 243），归并主域 61、公网裸 IP 0；skip-list 命中 `skip` 10 行、`manual` 1 行。
- **查重**：61 主域全走 stdin 喂 `check_coverage.py` → COVERED 40 / UNCOVERED 21（BRAND-ANCHOR 0）；21 未覆盖主域逐一检索 changelog 历史均无往期判定记录（新候选）。
- **补录明细**（16 域、5 文件、3 个新分组 + 3 处既有组追加，依据逐条留痕）：
  - **金山系 5 域 → `direct.yaml` 既有「金山办公 / WPS」组追加**：`kdocs.cn`（金山文档，WPS 在线文档，判据 2 同厂商兄弟域——direct 金山组已有 wps.cn/wpscdn.cn/qwps.cn/ksosoft.com/ksord.com；.cn 按用户 10-22 裁定）、`docer.com`（WPS 稻壳内容市场，命中子域 wps-docer-property.file.docer.com 自证 WPS 归属）、`ksyun.com`（金山云，ks3-cn-beijing 对象存储端点）、`ksyuncs.com`（金山云存储域变体，同轮 ksyun 成组先例）、`wpsdns.com`（WPS DNS，ksopush 推送端点，wps 前缀命名族）。
  - **国内导购 / 数据服务 5 域 → `direct.yaml` 新组「国内电商导购 / 数据服务」**：`smzdm.com`（什么值得买，国内知名导购平台，RDAP eName 2010 老牌注册 + DNSV5 NS 国内实证，用户 10-22 裁定「高度归属国内 → direct、不新建厂商文件」；22 子域 analytics-api 等高频）、`zdmimg.com`（smzdm 图片 CDN：zdm+img 命名 + RDAP eName/DNSV5 与 smzdm.com 完全同款，判据 3 主域+同品牌衍生域成对）、`hzchengdun.com`（杭州诚盾，RDAP 阿里云 HiChina + ALIBABADNS NS + A 记录 59.82.x 国内）、`soboten.com`（DNSPod 注册 + DoH CNAME 阿里云高防 aliyunddos1020.com，高度国内；soboten 与智齿 sobot.com 标签不同不适用判据 1）、`sensorsdata.cn`（神策数据，国内用户行为分析 SDK，.cn 按用户 10-22 裁定）。
  - `umeng.com` → `alibaba.yaml` 新组「友盟+ / Umeng」：友盟+，RDAP 阿里云注册 + NS 全 ALIBABADNS（阿里收购系实证），alibaba.yaml 已有独立子品牌先例（taobao/tmall/amap/alipay），判据 2 同厂商兄弟域 + 文件内成组约定；cnlogs/aspect-upush/errnewlog 等统计推送端点为功能性 SDK 非纯广告。
  - `tlivesdk.com` → `tencent.yaml` 既有「腾讯云」组追加：腾讯云 MLVB（移动直播）SDK 拉流域名（mlvbdc 子域 + 哈希前缀推拉流模式为腾讯云直播典型特征 + DNSPod 腾讯系注册 + 2024 新注册带 transfer/update prohibited 腾讯批量特征），tencent.yaml 已有腾讯云独立主域先例（myqcloud/qcloud/tencentcloud）。
  - **长桥证券 2 域 → `hk-broker.yaml` 既有「券商」组追加**：`longbridgeapp.com`（api-status 长桥 App 服务端，判据 2 同厂商兄弟域——文件已有 longbridge.com/.cn/longbridgewhale）、`pbkrs.com`（pub. 端点，bkrs 命名族与文件内 lbkrs.com/wbkrs.com/wbrks.com 同词根 + DoH CNAME 阿里云香港 ALB（长桥基建特征），判据 3 成对先例）。
  - **智谱 AI 2 域 → `direct-ai.yaml` 新组「智谱 AI / Z.ai」**：`bigmodel.cn`（智谱开放平台，.cn 国内大模型）、`z.ai`（智谱 AI 国际品牌 Z.AI（北京智谱华章，SEHK: 2513），zcode.z.ai 为 ZCode AI coding agent 官网（Wikipedia/官网实证）；oc-cn-domain 命中即 OpenClash 判定 CN 直连可达 + firefox 16 次访问成功，直连实证归 direct-ai；DoH CNAME 阿里云新加坡 ALB 仅为托管位置）。
- **未收录及原因**（广告/追踪类整批不落盘纪律，skip-list `skip` 4 项，先例 pangle-ads.com）：
  - `pangolin-sdk-toutiao.com` / `pangolin-sdk-toutiao1.com` → 字节穿山甲广告联盟 SDK（api-access 端点），skip-list `skip`。
  - `pglstatp-toutiao.com` → 穿山甲视频素材 CDN（pgl=pangolin；sf*-fe-tos/p26-be-pack-sign 端点；anti-AD GitHub issue #494 收录请求 + Netify 关联 TouTiao 应用双重佐证），skip-list `skip`。
  - `adhuanxiao.com` → 广告 SDK 疑似（ad 前缀 + sdk. 端点 + 火山引擎云托管 180.184.x，注册商新网与字节惯例不符判第三方广告公司，主体不明），skip-list `skip`。
- **整批跳过**（skip-list `skip` 命中 10 行审计照抄）：`antpeak.com`（14，无主端点）、`zorvian.com`（14，无主端点）、`hibchr.com`（12 含 plus.，无主端点）、`sg.mmstat.com`（3，阿里妈妈统计）、`static.cloudflareinsights.com`（2，reject 上游）、`www.clarity.ms`（2，reject 上游）、`www.codarka.com`（2，无主端点）、`ali-stats.jpush.cn`（1，reject 上游）、`this-url-does-not-exist-<uuid>.invalid`（1，RFC 2606 保留 TLD 探针）。
- **待人工确认**：`mdoelscope.ai`（manual-review 照抄：仿冒域 5 次 firefox，已在 issues-domain.md 表中不重复登记，待用户确认转 skip）；`wdfl.co` → **本轮新挂起**（manual：.co 无 RDAP 数据 + r. 子域 CNAME CloudFront 短链 + 1 次命中无进程，无归属线索，三处留痕 issues-domain.md #15 + skip-list `manual` + 本段）。
- **自检结果**：`find_duplicates.py` 业务文件间重复保持基线 1 条（`settings.crashlytics.com` direct/google），**本次新引入 0**——16 个新域名在 DUPLICATES.md 中 0 出现，DUPLICATES.md 与 HEAD 一致（duplicates.json 全量数据随规则数更新 +48 行）；报告口径 68 跨文件 / 26 文件内系未跟踪归档目录 `followups/` 旧 yaml 副本 + `config.yaml` 策略组名噪声（23）+ 基线 1 叠加，均非本轮引入。`yaml.safe_load` 五文件通过（payload：direct 294 / alibaba 14 / tencent 27 / hk-broker 12 / direct-ai 14，均与上轮基线 + 本次新增数吻合）；16 条新规则经 `check_coverage.py` 复核全部 COVERED（covered 16 / uncovered 0）。
- **AGENTS.md 同步延后**：本轮 skip-list 新增 5 项（pangolin-sdk-toutiao.com / pangolin-sdk-toutiao1.com / pglstatp-toutiao.com / adhuanxiao.com `skip` + wdfl.co `manual`），AGENTS.md「已裁决结论」清单同步按纪律延后至交互式会话（automation 轮写受保护文件必被 BLOCKED）。
- Git：main 提交 `b44637d` → push → 同步 `0 0`。

## 2026-10-23 漏网之鱼归类：东方财富系、银联、奇虎 360、字节电商 CDN 等 24 条补录（automation 轮）

- **数据来源**：`log/clashx-meta-log/2026-10-22_09-17-18`（cp 只读复制自 `~/.config/clash.meta/logs/` 昨日唯一文件夹，4 个日志文件；`log/clashx-meta-log/` 无上轮遗留存量，cp 前确认目标侧无同名防套娃）。
- **提取量**（结构化脚本，过滤伪域名 0、探针 0、私有 IP 0）：候选 177（`match Match` 16 / `oc-cn-domain` 161），归并主域 55、公网裸 IP 0；skip-list 命中 `skip` 21 行、`manual` 2 行。
- **查重**：55 主域全走 stdin 喂 `check_coverage.py` → COVERED 30 / UNCOVERED 25（BRAND-ANCHOR 0）；25 主域逐一检索 changelog 历史均无往期判定记录（新候选）。
- **补录明细**（24 域、4 文件、4 个新分组 + 2 处既有组追加，依据逐条留痕）：
  - **东方财富系 7 域 → `direct.yaml` 新组「东方财富 / 东方财富证券」**：`eastmoney.com`（RDAP 阿里云 2002 老牌注册 + alidns NS，国内财经门户/证券，本轮 32 子域 securities/mobappconfig 等）、`18.cn`（DoH NS vip3/vip4.alidns.com 与 eastmoney.com 完全一致，东方财富证券官方主域，tradegateway/tradenoticemix 交易端点）、`eastmoneysec.com`（DoH NS alidns 同款 + east money sec 字面）、`dfcfw.com`（东方财富网缩写，gbfek/gbres 端点）、`dfcfs.cn`（dfcf* 命名族 + DoH NS alidns + .cn 按用户 10-22 裁定归 direct）、`dflcs.cn`（df* 命名族 + appserverlisttx 子域 tx/mix 后缀同 18.cn 交易端点命名模式 + DoH NS alidns）、`emhudong.cn`（em* 命名族与同轮 30+ eastmoney emXXX 端点一致 + DoH NS alidns + gbapi A 记录全国内云厂商 + .cn 裁定；官网标题空，归组以命名族与同款 NS 为据）。
  - **银联 2 域 → `direct.yaml` 新组「银联 UnionPay」**：`95516.com`（95516 = 银联官方热线，appcashier 收银台 / base / open / switch / tysdk 支付 SDK 端点）、`cup.com.cn`（China UnionPay 缩写官方域名，antifraud / pay / bill 端点）。
  - **奇虎 360 3 域 → `direct.yaml` 新组「奇虎 360」**：`360.cn`（360 品牌字面）、`qhimg.com`（Qihoo Image，jspassport.ssl 通行证）、`qhres2.com`（Qihoo Resources，s.ssl 静态资源）——用户 2026-10-22 裁定不新建厂商文件、高度归属国内归 direct。
  - **`direct.yaml` 既有组追加 5 域**：`qibingdaojia.com` →「国内招聘 / 生活服务」组（首页标题实证「奇兵到家-全国家具,卫浴,智能锁,门窗,晾衣架-家居安装维修服务平台」+ RDAP 阿里云，wxapipreview 小程序预览端点 45 次）；`mihuashi.com`（首页标题「米画师 - 带给你自由、高效、专业的美术工作体验」+ RDAP 阿里云 2015 注册）、`bmcx.com`（RDAP 阿里云 HiChina 2005 老站 + alidns，便民查询网 wannianrili 万年日历）、`szxhdz.com`（官网标题「深圳市星火电子工程公司」+ RDAP 厦门易名注册 + DNSPod NS + 子域 CNAME 华为云 WAF）、`wxgateway.com`（RDAP DNSPod 注册 + dnsv5 NS + report-online.sh A 记录上海电信，tcsdk.com 同模式先例）→「国内平台 / CDN 杂项」组。
  - **字节系 4 域 → `bytedance.yaml`**：`toutiao.com` → 主组 douyin.com 后追加（今日头条主域，zhanzhang 站长端点，判据 5 品牌字面 + 厂商文件已落盘）；`ecombdimg.com`、`bytegoofy.com`、`bytelb.net` →「字节系 CDN / 配置」组追加——`ecombdimg.com`（抖店官方文档 op.jinritemai.com 实证 `.ecombdimg.com/obj/ecom-shop` 商品图片 URL + ICP 备案「电商静态资源服务」+ RDAP 阿里云注册，抖音电商图片静态资源域，DoH CNAME 白山云 bsgslb.com 调度国内 IP；判据 5）、`bytegoofy.com`（byte 命名族判据 4 + lf1-cdn-tos Feishu CDN 模式同 larkoffice / feishucdn 先例）、`bytelb.net`（byte 命名族判据 4 + direct-dualstack.eeft-lb-v3.lf 子域 + Lark Helper 进程，字节负载均衡端点）。
  - **海外杂项 2 域 → `proxy.yaml` 新组「漏网之鱼（2026-10-23 补录）海外杂项」**：`ctfassets.net`（Contentful Assets CDN，海外 headless CMS 标准资源域 images.ctfassets.net）、`statsigapi.net`（Statsig 实验平台 API 端点域，海外 SaaS）。
  - `unsloth.ai` → `proxy-ai.yaml`「AI 服务」组追加：Unsloth 开源 LLM 微调框架文档站（docs. 子域，WebKit 进程），同 muse.ai / mistral.ai / midjourney.com 先例。
- **未收录及原因**：`codarka.com` → 无主端点不归类（RDAP NameCheap 2025-05-12 新注册 + Cloudflare NS + www NXDOMAIN + 首页空响应，1 次命中无进程指向），同 antpeak.com / hibchr.com / zorvian.com 模式，skip-list `skip`。
- **整批跳过**（skip-list `skip` 命中 21 行审计照抄）：`cloudflareinsights.com`（2 子域 20 行，reject 上游）、`statcounter.com`（1 子域 8 行，网站访问统计）、`antpeak.com`（6 行，无主端点已裁决）、`clarity.ms`（4 子域 12 行，reject 上游）、`zorvian.com`（6 行，无主端点）、`hibchr.com`（2 子域 7 行，无主端点）、`etahub.com`（4 行，reject 上游）、`mmstat.com`（4 行，阿里妈妈统计）、`taboola.com`（2 子域 4 行，内容推荐广告）、`jpush.cn`（6 子域 6 行，reject 上游）。
- **待人工确认**（manual-review 2 行照抄，均已在 issues-domain.md 表中不重复登记）：`freloop.com`（×5：curl ×2 疑为上轮 automation RDAP 自查流量回写进 10-22 日志、其余 3 次同上轮 firefox 模式，连续第 2 轮）、`sitemana.com`（p. ×2 Google Chrome Helper，连续第 4 轮）。
- **自检结果**：`find_duplicates.py` 业务文件间重复保持基线 1 条（`settings.crashlytics.com` direct/google），**本次新引入 0**——本轮 24 个新域名在 DUPLICATES.md 中 0 出现（DUPLICATES.md 与 HEAD 一致）；报告口径 68 跨文件 / 26 文件内系未跟踪归档目录 `followups/` 旧 yaml 副本（67 跨 + 3 内）+ `config.yaml` 策略组名噪声（23）+ 基线 1 叠加，均非本轮引入。`yaml.safe_load` 四文件通过（payload 条数：direct 284 / bytedance 30 / proxy 887 / proxy-ai 38，均与上轮基线 + 本次新增数吻合）；24 条新规则经 `check_coverage.py` 复核全部 COVERED（covered 24 / uncovered 0）。
- **AGENTS.md 同步延后**：本轮 skip-list 新增 1 项（codarka.com `skip`），AGENTS.md「已裁决结论」清单同步按纪律延后至交互式会话（automation 轮写受保护文件必被 BLOCKED）。
- Git：main 提交 `<hash>` → push → 同步 `0 0`（hash 回填按既有纪律顺延下轮）。

## 2026-10-22 漏网之鱼归类：拼多多、揽岳 Lexmount、支付宝/蚂蚁、Apple AMPAE 等 14 条补录（automation 轮）

- **数据来源**：`log/clashx-meta-log/2026-10-21_09-17-30`（cp 只读复制自 `~/.config/clash.meta/logs/` 昨日唯一文件夹，4 个日志文件；`log/clashx-meta-log/` 无上轮遗留存量，cp 前确认目标侧无同名防套娃）。
- **提取量**（结构化脚本，过滤伪域名 6、探针 0、私有 IP 0）：候选 114（`match Match` 43 / `oc-cn-domain` 71），归并主域 67、公网裸 IP 0；skip-list 命中 `skip` 13 行、`manual` 4 行。
- **查重**：67 主域全走 stdin 喂 `check_coverage.py` → COVERED 49 / UNCOVERED 18（含 BRAND-ANCHOR 2）。
- **补录明细**（14 条新增 + 1 条扩域替换、6 文件、5 个新分组，依据逐条留痕）：
  - **拼多多 2 域 → `direct.yaml` 新组「拼多多」**：`pinduoduo.com`（abtk/apm-a/ta/th/xg 等 9 子域 oc 命中，国内电商巨头，用户 2026-10-22 裁定「高度归属国内 → direct.yaml」）、`pddpic.com`（pdd 品牌字面 + 与 pinduoduo.com 同批成组，img/avatar 子域图片 CDN）。
  - **揽岳智能 2 域 → `direct.yaml` 新组「揽岳智能 Lexmount」**：`lexmount.com` + `lexmount.cn`（`browser.lexmount.com` firefox 访问；直连首页实证「Lexmount | AI Browser Infrastructure」+ © 深圳市揽岳智能科技有限公司 + 粤ICP备2025476131号，LexBrowser AI 云浏览器平台，高度归属国内；.cn 主域由官网 JS 显式 zh 分流（browser.lexmount.cn），判据 1 同标签 TLD 零歧义补录；RDAP 阿里云 HiChina 注册）。
  - **支付宝 / 蚂蚁 2 域 → `alibaba.yaml` 新组「支付宝 / 蚂蚁集团」**：`alipay.com`（判据 5 alipay 品牌字面 + alibaba.yaml 阿里系文件已落盘；mdap. 端点 oc 命中；config.yaml「阿里巴巴」策略组默认 DIRECT）、`alipayobjects.com`（gw. 静态资源，RDAP NS1-4.ALIPAY.COM 蚂蚁自有 NS 实证）。
  - **阿里 CDN 2 域 → `alibaba.yaml`「CDN / 云」组追加**：`aliapp.org`（RDAP CSC 企业注册 + ns3-5.aliyun.com 阿里云 NS 实证，cdn.ynuf. 安全 JS CDN）、`alibabachengdun.com`（alibaba 品牌字面判据 5 + RDAP NS1/2.ALIBABADNS.CN/COM 阿里自有 DNS 实证，mum. 阿里云成都端点）。
  - `ampaeservices.com` → `apple.yaml` 新组「AMPAE Services」：RDAP COM LAUDE 品牌注册商 + A-D.NS.APPLE.COM 苹果自有 NS，DoH CNAME 链 `afs.ampaeservices.com → afs.ampservices.v.aaplimg.com → 17.57.10.x`（aaplimg.com Apple CDN 域 + AS714 IP 段）三重实证，Apple 媒体服务端点（afs. 无进程 oc 命中）。
  - `muse.ai` → `proxy-ai.yaml`「AI 服务」组追加：首页标题「Muse — Your Personal AI Agent」实证，海外 AI 服务需代理（firefox 31 次）。
  - `convex.dev` → `proxy.yaml`「漏网之鱼（2026-10-21 补录）海外杂项」组 convex.cloud 旁追加：判据 1 BRAND-ANCHOR `convex.cloud`@proxy.yaml 同标签 TLD 变体（上轮即以 convex.dev 官网标题实证补录 convex.cloud，本轮官网本体现身）。
  - `cdn-go.cn` → `direct.yaml`「国内平台 / CDN 杂项」组追加：用户 2026-10-22 裁定「.cn 全部归 direct.yaml」（curl 1 次 oc 命中）。
  - **RDAP 注册局端点 2 条 → `direct.yaml` 新组「域名查询 / RDAP」**：`DOMAIN,rdap.nic.download`、`DOMAIN,rdap.registry.cloud`（Agent 自用查询端点，AGENTS.md 已裁决先例 rdap.org/verisign.com/crt.sh → RDAP 组；精确主机避免兜注册局主域，同 rdap.centralnic.com 先例，curl 进程自证）。
  - **`google.yaml` 扩域替换 1 条**：`DOMAIN-SUFFIX,a.run.app` → `DOMAIN-SUFFIX,run.app`（判据 1 BRAND-ANCHOR a.run.app@google.yaml；run.app 全域属 Google Cloud Run，本轮命中部署 URL `bded8a3c6ae-1-1053047382554.us-central1.run.app`；原 a.run.app 覆盖的 antigravity 更新器子域为新规则子集，语义不变）。
- **未收录及原因**：
  - `freloop.com` → **新挂起待人工**（manual）：NameCheap 注册（2025-05）+ Cloudflare NS + 首页 429 / 直连 SSL 失败，firefox 访问主域 3 次无产品指向——同 pixpix.com 模式，三处留痕（issues-domain.md #14 + skip-list `manual` + 本段）。
  - `fbthirdpartypixel.com` → 广告/追踪类整批不落盘（Meta Pixel 第三方追踪域 metadotcom. 端点，先例 clarity.ms / mmstat.com），skip-list `skip`。
  - `sc-static.net` → 广告/追踪类整批不落盘（Snap Pixel 静态资源域，firefox 6 次），skip-list `skip`。
  - `this-url-does-not-exist-<uuid>.invalid` → RFC 2606 保留 TLD 连通性探针，伪域名不归类；skip-list 新增 `invalid` 后缀条目（后缀匹配覆盖未来 UUID 变体）。
- **整批跳过**（skip-list `skip` 命中 13 行审计照抄）：`clarity.ms`（4 子域 30 行，reject 上游）、`statcounter.com`（2 子域 30 行，网站访问统计）、`mmstat.com`（6，阿里妈妈统计）、`taboola.com`（3 子域 10 行，内容推荐广告）、`antpeak.com` / `zorvian.com`（各 1，无主端点已裁决）、`cloudflareinsights.com`（1，reject 上游）。
- **待人工确认**（manual-review 4 行照抄，前 3 项已在 issues-domain.md 表中不重复登记）：`sitemana.com`（p. ×8 Google Chrome Helper，连续第 3 轮）、`pixpix.com`（×5 firefox + www. ×1 curl，连续第 2 轮）、`byte-test.com`（perfops. ×6 firefox，连续第 2 轮）、`freloop.com`（×3 firefox，**本轮新登记**）。
- **自检结果**：`find_duplicates.py` 业务文件间重复基线 1 条（`settings.crashlytics.com` direct/google）不变，**本次新引入 0**——DUPLICATES.md 与 HEAD 逐字节一致；报告口径 68 跨文件 / 26 文件内系未跟踪归档目录 `followups/` 旧 yaml 副本（67 跨文件 + 3 文件内）+ `config.yaml` 策略组名噪声（23）+ 基线 1 叠加所致，均非本轮引入、非业务规则重复。`yaml.safe_load` 六文件通过（direct 267 / alibaba 13 / apple 103 / google 97 / proxy 885 / proxy-ai 37 payload）；14 条新增 + 1 条替换经 `check_coverage.py` 复核全部 COVERED（nic.download / registry.cloud 为 DOMAIN 精确主机命中，判据 8）。
- **AGENTS.md 同步延后**：本轮 skip-list 新增 4 项（fbthirdpartypixel.com / sc-static.net / invalid `skip` + freloop.com `manual`），AGENTS.md「已裁决结论」清单同步按纪律延后至交互式会话（automation 轮写受保护文件必被 BLOCKED）。
- Git：main 提交 `<hash>` → push → 同步 `0 0`（hash 回填按既有纪律顺延下轮）。

## 2026-10-22 fill-domains-from-log skill v2.9.0：issues-domain.md 只保留待判定域名，定案记录收敛到 changelog（main 直接提交，交互会话）

- **触发**：用户要求——流程上 issues 只保留待处理的 domain，记录写到 changelog 就可以。
- **skill v2.9.0 改动**（`.agents/skills/fill-domains-from-log/SKILL.md`）：
  - 第 6b 节「文件定位」明确：`issues-domain.md` **只保留待判定域名**——定案去向与依据只写 `changelog.md`，本表不留定案记录段；行被移除即净出，表始终等于「当前待判定集合」。
  - front matter description、第 13 节核对项同步（定案记录只写 changelog，表不留定案段）。
- **issues-domain.md 整改**：移除 10-22 裁定轮在表尾留的「2026-10-22 定案记录」段——15 项定案去向与依据在 changelog「2026-10-22 issues-domain 用户裁定」条目已完整留痕，无信息损失；表现在为纯待判定表（13 项，与 skip-list `manual` 段一致）。
- **AGENTS.md 同步**（工作区改动，**未提交**）：blockquote 补「表只保留待判定域名，定案记录以 changelog 为准」clause；文件内用户未完成的 SPEC/ 重构继续不打包。
- **MEMORY.md 同步**（随本轮提交）：目录结构节与 Skill 流程裁决节补「表只保留待判定域名，定案记录只写 changelog」。
- **自检**：`grep -c '^| [0-9]' issues-domain.md` = 13 = skip-list manual 段条目数；全文已无「定案记录」段残留；无 yaml 规则改动，不涉及 find_duplicates / safe_load。
- Git：main 提交 `<hash>` → push → 同步 `0 0`。

## 2026-10-22 issues-domain 用户裁定：15 项落盘（direct 9 / proxy 6），13 项继续挂起（交互轮）

- **触发**：用户对 `issues-domain.md` 待人工判定表给出裁定——**`.cn` 全部加入 `direct.yaml`；agent 判断高度归属国内的也加入 `direct.yaml`；不需要新建厂商文件**（海外知名公司杂项归 `proxy.yaml`）；无国内实证且无海外公司归属的继续挂起，不强行归类。
- **查重**：15 个待落盘主域全部走 `check_coverage.py` stdin → UNCOVERED 15（BRAND-ANCHOR 仅 `ntp.org.cn` 命中 `0.openwrt.pool.ntp.org`/`ubuntu.pool.ntp.org` 两个 NTP pool 锚点，均为 pool 子域而非 `ntp.org.cn` 本身，不构成覆盖）。
- **补录明细**（15 域、2 文件、5 个新分组）：
  - **`direct.yaml` 9 条**：新组「NTP 时间服务（2026-10-22 漏网之鱼补录）」`ntp.org.cn`（.cn，国内 NTP 池 `cn./edu.` 子域，Lark Helper；直连组已有 OpenWrt NTP 先例）；新组「国内电商 / 厂商官网（2026-10-22 漏网之鱼补录）」`jd.com`（京东）、`mi.com`（小米）、`qualcomm.cn`（高通中国官网，.cn）、`cloudflare-cn.com`（Cloudflare 中国站）；新组「国内平台 / CDN 杂项（2026-10-22 漏网之鱼补录）」`oceanengine.com`（字节旗下巨量引擎）、`sinaimg.cn`（新浪图床，.cn）、`yhgfb-cn-static.com`（Feishu 进程 CDN，`lf-rc1.` 子域）、`tcsdk.com`（DNSPod 注册 + 腾讯 `ns-open` NS + EdgeOne，国内 SDK/CDN 端点）。
  - **`proxy.yaml` 6 条**：新组「Logitech（2026-10-22 漏网之鱼补录）」`logitech.io` / `logitech.com` / `logitechg.com`（罗技 Options+ 遥测与更新端点，海外公司不新建厂商）；新组「漏网之鱼（2026-10-22 补录）海外杂项」`zoom.us`（Zoom 主域 + `st1.` 子域）、`temu.com`（跨境电商）、`photon.codes`（无国内实证，按海外杂项兜底）。
- **继续挂起 13 项**（不满足「.cn / 高度国内」，亦无海外公司归属，按「不强行归类」纪律留在 `issues-domain.md`）：`applogcdn.com`、`mdoelscope.ai`（仿冒域，AGENTS.md 已裁决不补录，待用户确认转 skip）、`123169.xyz`、`111666.best`、`999831.xyz`（Cloudflare 隐私保护三连，firefox 高频，疑用户自建服务）、`yjz.hk`、`tsight.io`、`nsvcs.net`、`ns1pcdn.net`、`sitemana.com`、`featureassets.org`、`pixpix.com`、`byte-test.com`（阿里云/alidns 国内倾向但非「高度国内」实证）。`mdoelscope.ai` 用户本轮未表态，按原状留表。
- **三处同步**（skill 第 6b 节定案闭环）：`issues-domain.md` 移除 15 行（28 → 13，表尾新增「2026-10-22 定案记录」段）；skip-list `manual` 移除同 15 项（28 → 13）并补裁定注释；AGENTS.md「已裁决结论」补裁定规则行 + 挂起清单刷新为 13 项（**工作区改动，未提交**——文件内有用户未完成的 SPEC/ 重构，不打包）；`.agents/memory/MEMORY.md` 同款同步（随本轮提交）。
- **自检结果**：`find_duplicates.py` 业务文件间重复保持基线 1 条（`settings.crashlytics.com` direct/google），本次新引入 0；15 条新规则经 `check_coverage.py` 复核全部 COVERED；`yaml.safe_load` 校验通过（direct.yaml 260 / proxy.yaml 884 条 payload）。
- Git：main 提交 `<hash>` → push → 同步 `0 0`。

## 2026-10-22 fill-domains-from-log skill v2.8.0：证据不足项登记 issues-domain.md 待人工表，既有 28 项 manual 挂起项种子导入（main 直接提交，交互会话）

- **触发**：用户要求——对于证据不足无法判定归属的域名，写入 `issues-domain.md` 用表格列出，留用户判定。
- **skill v2.8.0 改动**（`.agents/skills/fill-domains-from-log/SKILL.md`）：
  - **新增第 6b 节「issues-domain.md 登记（证据不足项的最终去向）」**：第 6 步 RDAP/DoH 查询后仍无法判定归属的主域（含判据 5「无锚点厂商文件」的大型公司主域，如 `jd.com` / `mi.com` / `zoom.us`——automation 不代建厂商文件），在 changelog「待人工」+ skip-list `manual` 之外**必须写入仓库根 `issues-domain.md` 待人工表**（7 列：`# | 域名 | 登记日期 | 命中子域（次数） | 进程 | 已查证据 | 存疑点 / 待定夺`）；已在表不重复登记；按登记日期升序（长期挂起项保持可见）；命中数据必须取日志实证不得凭记忆；**行只许因用户定案移除**（补录 yaml 或裁决不收录两种闭环），agent 不得自行删行；`skip` 类已裁决项（无主端点/广告追踪/reject 上游/伪域名）不进表；automation 可直接追加（非受保护文件）。
  - 全文同步：处理流程框图（第 6 步后接 6b 分支）、核心原则 1（三处留痕）、第 0 节对齐检查（增 issues-domain.md ↔ skip-list manual 一致性）、第 2 节（manual-review 段与 skip-list 维护入口补表格视图）、第 5 节（裁决规则两条 bullet）、第 6 节（末两条 bullet）、第 10 节（暂存清单补 issues-domain.md）、第 13 节（changelog 模板 + 新增 issues-domain.md 核对项，收尾改四件）、第 14 节（新增两条硬性约束）。
- **issues-domain.md 种子导入**（新文件，已入 git 跟踪）：既有 skip-list `manual` 全集 **28 项**一次性建表——2026-10-11~10-15 历史挂起 4 项（`oceanengine.com`、`ntp.org.cn`、`yhgfb-cn-static.com`、`logitech.io`，按 changelog「连续第 N 轮遗留」反推登记日期）、10-17 轮 4 项（`applogcdn.com`、`photon.codes`、`temu.com`、`mdoelscope.ai`）、10-18 轮 1 项（`logitechg.com`）、10-20 轮 10 项（`logitech.com`、`123169.xyz`、`111666.best`、`999831.xyz`、`yjz.hk`、`tsight.io`、`nsvcs.net`、`ns1pcdn.net`、`sitemana.com`、`featureassets.org`）、10-21 轮 9 项（`jd.com`、`mi.com`、`zoom.us`、`qualcomm.cn`、`cloudflare-cn.com`、`sinaimg.cn`、`tcsdk.com`、`pixpix.com`、`byte-test.com`）。**命中子域/次数/进程全部从 `log/.archive/` 已处理日志实测 grep 补全**（10-17/10-18/10-19/10-20 四批日志），非凭记忆填写。
- **AGENTS.md 同步**（交互会话动作，已改工作区）：目录结构树补 `issues-domain.md` 行；「已裁决结论」blockquote 后补 `manual` 项表格视图说明。**注意：AGENTS.md 工作区另有用户未提交的 SPEC/ 重构改动（§3 followups / §6 SPEC / §13 git 指针，2026-10-19 晚引入），本轮未纳入提交**，留待用户自行处置；`.agents/memory/2026-10-19.md` 的 DNS 治理未提交改动同样未动。
- **extract 脚本 README 同步**：manual-review 段与 skip-list.txt 节补 `issues-domain.md` 表格视图注记。
- **自检**：issues-domain.md 28 行与 skip-list `manual` 段逐条比对一致（28 = 28）；`git status` 确认本轮仅暂存 5 个文件（SKILL.md / issues-domain.md / extract README / changelog.md / 当日 memory），`reject.yaml` 未暂存；无 yaml 规则改动，不涉及 find_duplicates / safe_load。
- Git：main 提交 `<hash>` → push → 同步 `0 0`。

## 2026-10-21 漏网之鱼归类：腾讯云系 9 域、网易 CDN、海外杂项等补录 42 规则（automation 轮）

- **数据来源**：`log/clashx-meta-log/2026-10-20_08-40-01`（cp 只读复制自 `~/.config/clash.meta/logs/`，昨日 1 个文件夹 5 个日志文件，含 2 个 core 日志——10-20 当天内核重启一次；`log/clashx-meta-log/` 无上轮遗留存量，cp 后 `diff -rq` 校验与源一致）。
- **提取量**（结构化脚本，已过滤伪域名 4、探针 0、私有 IP 0）：候选 190（`match Match` 93 / `oc-cn-domain` 97），归并主域 92、公网裸 IP 0；skip-list 命中 `skip` 20 行、`manual` 7 行（本轮前口径）。
- **查重**：92 主域全走 stdin 喂 `check_coverage.py` → COVERED 31 / UNCOVERED 61（含 BRAND-ANCHOR 19）。
- **并发冲突处理**：本轮查重后，用户交互轮提交 `e2a6302`（13:51，`openai.yaml` 补录 `sora.com`）与本轮独立裁决重叠；本轮已撤销自己的 Sora 组追加、保留用户版本，`sora.com` 计入已覆盖不重复补录。
- **补录明细**（42 条规则、12 文件、13 个分组，依据逐条留痕）：
  - **腾讯云系 6 域 → `tencent.yaml`「腾讯云」组追加**：`qcloud.com`（判据 4 qcloud* 命名族、`myqcloud.com` 先例；RDAP MarkMonitor 上海 + NS ns1-4.qq.com 实证）、`qcloudimg.com`（判据 4；RDAP MarkMonitor 上海 + ns-open.qq.com）、`tencentcloud.com`（判据 5 tencent 字面；RDAP ns-open.qq.com + DoH CNAME 腾讯 EdgeOne）、`tencent-cloud.com`（判据 1 BRAND-ANCHOR `tencent-cloud.cn`@tencent.yaml）、`tencentcs.cn`（判据 5；腾讯云 COS 官方存储桶域，RDAP 404 系 .cn 无数据）、`cloudcachetci.com`（RDAP MarkMonitor + ns-open.qq.com 腾讯实证，腾讯云国际 CDN 缓存域，同批 `cloudcache.tencent-cloud.com`/`cloudcache.tencentcs.cn` 场景）。
  - **腾讯账号 / 内部办公 3 条 → `tencent.yaml` 新组**：`DOMAIN,api.account.tencent.com` + `DOMAIN,oauth2.account.tencent.com`（判据 6 `*.tencent.com` 精确子域零歧义安全区）、`woa.com`（RDAP MarkMonitor 上海 + ns-open.qq.com 腾讯实证，WoA 腾讯内部办公域；`yehe.woa.com` firefox 访问）。
  - `bytecdn.com` → `bytedance.yaml`「字节系 CDN / 配置」组：判据 4 byte* 命名族；DoH CNAME 链实证 `lf-arcosite.bytecdn.com.bytedns3.com`（字节自有 DNS 调度域）→ queniubg.com 海外节点。
  - **网易 2 域 → `netease-music.yaml` 新组「网易门户 / CDN」**：`DOMAIN,www.163.com`（判据 1 BRAND-ANCHOR `music.163.com`/`api.iplay.163.com` 同标签 + 判据 8 精确主机规则不覆盖主域）、`127.net`（RDAP NS ns1-8.nease.net/166.com 网易自有 NS 实证，注册 1998；`necaptcha.nosdn.127.net` = 网易易盾验证码 + 网易对象存储 CDN）。
  - `xhscdn.com` → `xhs.yaml` 新组「小红书 CDN」：判据 5 xhs 品牌字面 + `xhs.yaml`（小红书）已落盘；`fe-static.xhscdn.com` 小红书前端静态资源。
  - **`proxy.yaml` 16 条**：`yahoo.co.jp`（判据 1 BRAND-ANCHOR yahoo.com@proxy.yaml:769，追加锚点旁）、`nintendo.co.jp`（判据 1 nintendo.com/net 锚点旁）、`1password.com`（「密码管理器」组 bitwarden.com/net 先例）、`kali.download`（「Linux 社区」组，Kali 官方下载域；RDAP Gandi + Cloudflare 海外）、`gitlab.com`（「开发者工具」组，Git 托管海外服务，schemastore.org 类比）、`net.coffee`（「网络检测工具」组追加——HTTP 首页标题「IP 查询 - IP分流测试」实证 + 哈希子域模式同 `dnscheck.tools`，10-19 DNS 泄露排查场景延续；RDAP Spaceship + Cloudflare，2025-07 新注册）、新组「漏网之鱼（2026-10-21 补录）海外杂项」10 域：`bbc.com`（国际媒体，同文件 nyt.com 先例）、`shopify.com`、`noon.com`、`takealot.com`、`mlstatic.com`（海外电商，直连不稳定）、`producthunt.com`、`signal.org`、`apify.com`（海外知名服务兜底）、`convex.cloud`（Convex 后端平台部署域 `wry-manatee-359.convex.cloud`，convex.dev 官网标题实证）、`mupdf.com`（MuPDF 官网，python3.12 = PyMuPDF 更新检查，RDAP Gandi 海外）。
  - **`direct.yaml` 4 条**：`sony.jp`（判据 1 BRAND-ANCHOR sony.com@direct.yaml:132 锚点旁，索尼日本官网可直连）、新组「域名 / IP 查询」：`ip.cn`（DoH 解析与 ip138.com 共享 138.113.62.x 段 + oc 类别国内直达；RDAP 404 系 .cn）、`ip138.com`（国内老牌 IP 查询站，RDAP eName + DNSPod dnsv4 国内实证）、新组「域名查询 / RDAP」：`DOMAIN,rdap.centralnic.com`（AGENTS.md 明文 Agent 自用查询端点 → RDAP 组 + curl(3) 进程自证 + 同组 rdap.org/verisign.com/crt.sh 成组先例；精确主机避免兜 CentralNic 注册商主域）。
  - **`proxy-ai.yaml` 2 条 → 「AI 服务」组追加**：`mistral.ai`（Mistral AI 法国模型公司，RDAP Cloudflare 留痕）、`midjourney.com`（Midjourney AI 绘图）——需代理 AI 服务无厂商专属文件，按 proxy-ai 兜底。
  - **`streaming.yaml` 2 条**：`nflxext.com`（netflix 组追加，判据 2 同厂商兄弟域——`assets.nflxext.com` Netflix 静态资源）、`crunchyroll.com`（新组，Crunchyroll 动漫流媒体，同文件流媒体主题）。
  - `cdninstagram.com` → `meta.yaml`：判据 5 instagram 品牌字面 + `instagram.com` 已落盘（Instagram CDN `static.cdninstagram.com`）。
  - **`crypto.yaml` 2 条**：`binance.info`（判据 1 BRAND-ANCHOR binance.com@crypto.yaml:5 锚点旁）、`crypto.com`（Crypto.com 交易所，同文件 binance/okx/bybit 交易所先例）。
  - `stripe.network` → `microsoft.yaml`：判据 1 BRAND-ANCHOR stripe.com@microsoft.yaml:87 锚点旁（`m.stripe.network` Stripe 移动端点，CodeBuddy Studio Helper 进程）。
  - `naver.com` → `line.yaml` 新组「Naver」：判据 1 BRAND-ANCHOR line.naver.jp@line.yaml:5（naver 标签同 TLD 变体；Naver 门户与 LINE 同属 Naver 集团）。
- **未收录及原因**：
  - COVERED 31 项整批跳过（规则集先于本地 yaml 匹配，不代表规则缺失）：`bilibili.yaml` 5（hdslb/bilibili/bilivideo.com/bilivideo.cn/biliimg）、`wechat.yaml` 5（qlogo.cn/qpic.cn/weixinbridge/weixin/wechat.com）、`steam.yaml`（steampowered.com）、`baidu.yaml`（baidu.com）、`direct.yaml` 8（rdap.org/digicert.cn/mountaintoys.cn/verisign.com/arin.net/apnic.net/iana.org/ipip.net）、`proxy.yaml` 4（dnscheck.tools/icanhazip.com/surfsharkdns.com/addr.tools）、`openstreetmap.org`、`publicinterestregistry.org`、`deepseek.com`（direct-ai）、`wise.com`（us-payment）、`twitchcdn.net`（streaming）、`servicewechat.com`（wechat）。
  - 广告/追踪类 9 主域不落盘（AGENTS.md「整批不落盘」纪律，只记录不判断、不核对 reject.yaml；已入 skip-list `skip` 模式）：`creativecdn.com`、`criteo.com`、`everesttech.net`、`mathtag.com`、`mookie1.com`、`teads.tv`、`iprsoftwaremedia.com`（进程均 Chrome Helper）、`pangle-ads.com`（字节穿山甲国际广告平台 analytics 端点，Chrome）、`mmstat.com`（友盟+/阿里妈妈网页统计——RDAP 阿里云注册 + SOA alibabadns.com 阿里系实证，但统计追踪场景按纪律不落业务文件）。
  - `sora.com`：用户交互轮 `e2a6302` 已补录 `openai.yaml`，本轮去重。
  - `byte-test.com`：byte* 字面但注册模式（阿里云 + alidns NS，2021 注册）与字节域名惯例（MarkMonitor + bytedns）不符，`perfops.byte-test.com` CNAME `bplslb.com`（自有 bpldns NS，2022 注册）无定论——不强行按判据 4 归类，留人工。
- **待人工确认**（本轮新增 9 项，均入 skip-list `manual`）：`jd.com`（京东官网，大型公司宜建独立厂商文件，automation 不代建——`asus.com` 先例）、`mi.com`（小米官网，同前）、`zoom.us`（Zoom 品牌主域无厂商文件）、`qualcomm.cn`（高通中国，qualcomm 字面无厂商文件，判据 5）、`cloudflare-cn.com`（Cloudflare 中国站，cloudflare 字面无厂商文件，判据 5）、`sinaimg.cn`（新浪图床，新浪系 weibo.com/sina.com.cn 全库未覆盖，宜建新浪系文件待用户定夺）、`tcsdk.com`（DNSPod 注册 + 腾讯 ns-open NS + EdgeOne 403，疑国内 SDK/广告端点，无品牌指向）、`pixpix.com`（GoDaddy + Cloudflare 无主端点，firefox 访问 www. 主站，同 `123169.xyz` 模式）、`byte-test.com`（见上）。既有挂起本轮命中 7 行照抄：`edu.ntp.org.cn`/`cn.ntp.org.cn`（Lark Helper ×14/×8）、`p.sitemana.com`（Chrome ×8）、`i.111666.best`（firefox ×6）、`api.123169.xyz`、`updates.optionsplus.logitechg.com`、`cf.999831.xyz`。
- **自检结果**：`find_duplicates.py` 跨文件重复 68 条中 67 条涉及未跟踪 `followups/active/` 存档副本（含 followups 内 OpenAI/AI/Spotify/弃用等存档 yaml 与业务 yaml 天然重合），业务文件间重复保持基线 1 条（`settings.crashlytics.com` direct/google），**本次新引入 0 项**（发现并修复 1 项并发引入的 intra-file 重复：openai.yaml `sora.com` 与用户提交 `e2a6302` 重叠，已撤销本轮追加）；文件内重复 26 条 = `config.yaml` 策略组/DNS 值噪声 23 + `followups/active` 存档 3，业务文件 0。42 条新规则经 `check_coverage.py` 复核全部 COVERED。`yaml.safe_load` 校验通过（payload 条数）：tencent 26 / bytedance 26 / netease-music 26 / xhs 2 / proxy 878 / direct 251 / proxy-ai 36 / streaming 13 / meta 28 / crypto 28 / microsoft 72 / line 21；openai.yaml 13（未编辑，HEAD 状态）。skip-list 消化验证：同日志重跑候选 190→170、manual 18 行、skip 29 行，数字自洽。
- **AGENTS.md 同步延后**：本轮新增 18 条已裁决项（9 skip + 9 manual）已落 skip-list + changelog；AGENTS.md「已裁决结论」清单为受保护文件，同步留待交互式会话（第 0 节对齐检查）。
- Git：main 提交 `<hash>` → push → 同步 `0 0`。

## 2026-10-21 openai.yaml：补录 sora.com（交互轮）

- **触发**：用户直接指定将 `sora.com` 添加到 `openai.yaml`。
- **查重**：`check_coverage.py sora.com` → UNCOVERED（BRAND-ANCHOR 0），全库无既有覆盖。
- **补录明细**：`sora.com` → `openai.yaml`，规则 `DOMAIN-SUFFIX,sora.com`，紧邻 `chatgpt.com` / `openai.com` 产品主域之后：Sora 为 OpenAI 官方视频生成产品，同文件已有两产品主域成组先例（判据 5——品牌归属明确且厂商文件已落盘，产品域与厂商主域同文件维护）。
- **自检结果**：`find_duplicates.py` 跨文件重复 68 条中 67 条均涉及未跟踪本地目录 `followups/active/2026/2026-10/`（任务存档旧配置 yaml 副本，与业务 yaml 天然大面积重合），业务文件间重复保持基线 1 条（`settings.crashlytics.com` direct/google），**本次新引入 0 项**（`sora.com` 不在报告中）；文件内重复 26 条 = `config.yaml` 策略组/DNS 值噪声 23 + `followups/active` 存档副本 3，业务文件 0。`openai.yaml` payload 13 条，`yaml.safe_load` 通过。
- **Git 操作链**：`git fetch origin` + `origin/main...HEAD` 双向 `0 0` → 显式暂存 `openai.yaml` + `changelog.md` + `scripts/find-duplicates/DUPLICATES.md` + `scripts/find-duplicates/duplicates.json` → commit → push → 复核 `0 0`。

## 2026-10-20 漏网之鱼归类：DNS 泄露排查工具链、字节系、RDAP 等补录 19 域（automation 轮）

- **数据来源**：`log/clashx-meta-log/2026-10-19_09-47-52`、`2026-10-19_22-53-45`、`2026-10-19_23-59-44`（cp 只读复制自 `~/.config/clash.meta/logs/`，昨日 3 个文件夹共 14 个日志文件；`log/clashx-meta-log/` 无上轮遗留存量）。背景：用户 10-19 晚 22:40–23:50 进行 DNS 泄露排查（详见 `.agents/memory/2026-10-19.md`），产生大量网络检测站流量，为本轮候选主力。
- **提取量**（结构化脚本，已过滤伪域名 43、探针 0、私有 IP 0）：候选 670（`match Match` 566 / `oc-cn-domain` 104），归并主域 62 + 公网裸 IP 3（`120.53.53.53`、`1.1.1.1`、`8.8.8.8`）；skip-list 命中 `skip` 10 行（映射 `clarity.ms` 6 子域、`cloudflareinsights.com`、`antpeak.com`/`hibchr.com`/`zorvian.com`）、`manual` 4 行（`logitech.io`、`logitechg.com`、`ntp.org.cn`×2）。
- **查重**：62 主域 + 3 IP 全走 stdin 喂 `check_coverage.py` → COVERED 26（含 3 IP）/ UNCOVERED 39 / BRAND-ANCHOR 0。
- **补录明细**（19 域、4 文件、8 个分组）：
  - `douyin.com` → `bytedance.yaml`「ByteDance / 字节跳动」主组：判据 5——抖音为字节核心品牌、厂商文件已落盘，子域 `tos-d-x-lf.douyin.com` 由 Trae CN Helper（字节系进程）访问，双佐证。
  - `bytedancevod.com` → `bytedance.yaml`「字节系 CDN / 配置」组（组头日期合并至 10-20）：判据 4——bytedance 品牌字面 + Trae CN Helper 进程，同组既有 `bytescm.com`/`bytednsdoc.com` 先例。
  - `marketbeat.com` → `fin-media.yaml`「财经媒体」组：美股市场数据/资讯站，Chrome 访问 `www.marketbeat.com` 18 次，同组既有 `seekingalpha.com`/`investing.com`。
  - 网络检测工具 9 域 → `proxy.yaml`「漏网之鱼（2026-10-20 补录）网络检测工具」组（海外服务、国内直连不稳，均为 DNS 泄露排查场景）：`icanhazip.com`（Cloudflare IP echo，110 次）、`ipleak.net`（DNS/IP 泄露测试，300+ 检测子域）、`dnscheck.tools`（DNSSEC 检测，80+ 子域）、`surfsharkdns.com`（Surfshark VPN DNS 测试探针）、`addr.tools`（IP 查询）、`ip-api.com`（IP 地理查询，edns 检测子域）；`brokendnssec.net`、`every1dns.net`、`encryptedsni.com` 三域 RDAP 实证同一所有者（同 NS `carl/cruz.ns.cloudflare.com`、同 2018-08 注册期，`is-doh/is-dot/is-cf.help` 命名），为配套 DNS 检测探针组。
  - `openstreetmap.org` → `proxy.yaml`「漏网之鱼（2026-10-20 补录）地图瓦片」组：OSM 瓦片源 `a/b/c.tile.openstreetmap.org`（firefox 18 次），国内直连不稳。
  - `b-cdn.net` → `proxy.yaml`「漏网之鱼（2026-10-20 补录）CDN 服务商」组：RDAP NS `ns1/2/3.bunnydns.com` 实证 BunnyCDN 共享分发域。
  - `comparitech.com` → `proxy.yaml`「漏网之鱼（2026-10-20 补录）海外杂项」组：VPN/安全产品比较内容站（WorkBuddy Helper，DNS 泄露调研附带）。
  - `apnic.net` + `arin.net` → `direct.yaml`「域名查询 / RDAP（2026-10-20 漏网之鱼补录）」组：`rdap.apnic.net`/`rdap.arin.net`，同文件成组先例 `rdap.org`/`verisign.com`/`publicinterestregistry.org`（判据 2）。
  - `iana.org` → 同组：`data.iana.org` 为 IANA 域名体系基础设施（root zone 数据，DNSSEC 检测访问），国内可直连。
  - `doh.pub` → `direct.yaml`「公共 DNS / DoH（2026-10-20 漏网之鱼补录）」组：腾讯 DNSPod 公共 DoH 端点，国内服务可直连。
- **未收录及原因**：
  - COVERED 26 项整批跳过（规则集先于本地 yaml 匹配，不代表规则缺失）：`bilibili.yaml` 7 主域（hdslb/bilibili/bilivideo.com/bilivideo.cn/biligame/biliimg/biliapi）、`wechat.yaml` 5 主域（weixinbridge/qpic/qlogo/weixin/wechat.com）、`direct.yaml` 8 主域（zhipin/bosszhipin/mountaintoys.cn/rdap.org/ipip.net/jsdelivr/publicinterestregistry.org/verisign.com）+ IP `120.53.53.53`、`baidu.yaml`、`firefox.yaml`（mozilla.com）、`proxy.yaml`（schemastore.org）、IP `1.1.1.1`（dns.yaml+proxy.yaml）、IP `8.8.8.8`（dns.yaml+google.yaml）。
  - 广告/追踪类 9 主域不落盘（AGENTS.md「整批不落盘」纪律，只记录不判断、不核对 reject.yaml）：`fastly-analytics.com`、`statcounter.com`、`marketo.net`、`taboola.com`、`appier.net`、`mfadsrvr.com`、`onetag-sys.com`、`outbrain.com`、`rfihub.com`——进程均 Chrome Helper / firefox。已入 skip-list（`skip` 模式，原因注明广告/追踪类）防下轮重复处理。
  - 证据不足留人工 10 项（已入 skip-list `manual` 模式，均经 RDAP/DoH 查证后无结论）：`logitech.com`（判据 5 无 `logitech.yaml` 锚点，`updates.logitech.com`，与 logitech.io/logitechg.com 同族）；`123169.xyz`（Dynadot + Cloudflare NS 隐私保护，无归属线索，但 firefox 主动高频访问 `api.` 子域 26 次）、`111666.best`（同模式，24 次）、`999831.xyz`（同模式，3 次）——用户主动访问待确认用途；`yjz.hk`（.hk 无 RDAP 数据 + Cloudflare A 记录）；`tsight.io`（WorkBuddy Helper 访问，无线索）；`nsvcs.net`（AWS Route53 NS，`ingesteer.services-prod.` 遥测摄入端点，无品牌指向）；`ns1pcdn.net`（CSC 企业注册 + NS1，与 `mountaintoys.cn` 同批 CDN 子域模式但判据 2 不满足，无品牌锚点）；`sitemana.com`（Squarespace + CloudFront A 记录，疑似广告验证但证据不足）；`featureassets.org`（MarkMonitor 企业域 + GCP A 记录，疑似追踪但证据不足）。
- **待人工确认**（skip-list `manual` 全集 19 条目，本轮命中 4 + 新增 10）：`logitech.io`（`flow.logitech.io` logioptionsplus_agent ×92）、`logitechg.com`（×2）、`ntp.org.cn`（`edu.`/`cn.` Lark Helper ×15/×9）为既有挂起命中；本轮新增 10 项见上；其余既有挂起未命中（oceanengine.com、yhgfb-cn-static.com、applogcdn.com、temu.com、photon.codes、mdoelscope.ai）。
- **自检结果**：`find_duplicates.py` 业务文件间跨文件重复 1 条 = 历史基线（`settings.crashlytics.com` direct/google），**本次新引入 0 项**；本轮 19 个新增域经 duplicates.json 全库比对（含 followups/ 存档副本）零重复；42 个业务文件内重复 0。报告总量膨胀（跨文件 1343 / 文件内 34）系上轮交互会话引入的未跟踪目录 `followups/active/2026/2026-10/`（任务存档旧配置 yaml 副本，与根目录业务 yaml 天然大面积重合）与 `config.yaml` 策略组/DNS 值噪声（23 条）——非业务规则重复；`followups/` 归属 SPEC/FOLLOWUPS.md 管辖，本轮不动，其存档 yaml 是否纳入 .gitignore 待交互式会话裁决。`yaml.safe_load` 校验通过：bytedance.yaml 25 / fin-media.yaml 12 / proxy.yaml 862 / direct.yaml 247 条 payload。
- **AGENTS.md 同步延后**：本轮新增 19 条已裁决项（9 skip + 10 manual）已落 skip-list + changelog；AGENTS.md「已裁决结论」清单为受保护文件，同步留待交互式会话（第 0 节对齐检查）。
- Git：main 提交 `<hash>` → push → 同步 `0 0`。

## 2026-10-19 AGENTS.md 修订：修正 3 处事实过期 + 对齐 skip-list + 补齐 4 处文档缺口（交互轮）

- **触发**：用户要求审查 AGENTS.md 可优化点；审查方式为与仓库实际状态逐项交叉核对（`ls` / `git status` / `git log` / skip-list / 脚本 docstring / changelog 格式 / README 表）。
- **P0 事实过期修正**：
  - `proxy.yaml` WhatsApp 误写注释头：文档记「784 行、43 条」，实测 **790 行、其后 135 条**（`grep -n` 定位 + 行计数核实；该组为 Google 系域名 `1e100.net` / `appspot.com` 等，新增规则历年追加在最后一个注释头下导致膨胀）。`direct.yaml`「腾讯云-香港」同步校准为 44–177 行 133 条（实测行计数）。
  - `domain-distribution.html` 已不存在（`ls` 确认），从「仓库状态」移除该条。
  - changelog 标题格式规范由 `（<branch> → <merge commit>）` 改为 `（<轮次>，如 automation 轮 / 交互轮）`——2026-10-17 取消分支制后实际条目均无 branch / merge commit。
- **P1 漂移与缺口补齐**：
  - 已裁决清单对齐 skip-list：补 `www.z` / `www.zhipin`（WorkBuddy AI Helper 截断主机名，2026-10-19 裁决入 skip-list）；「统计口径」伪域名过滤示例同步补列。
  - `.gitignore` 快照补 `__pycache__/` 与 `.config`（实际文件 9 项，文档原列 7 项）。
  - 「仓库状态」与「重复规则自检闭环」补 `config.yaml` 说明：未跟踪也未 gitignore，`find_duplicates.py` 会扫到它，其 intra-file「重复」实为策略组名 / DNS 配置值噪声（2026-10-19 实测 23 条），不是规则重复，避免误判为新引入。
  - 「常用命令」补 `check_coverage.py` stdin 批量用法与「`-` 与位置参数混用会吞掉 stdin」陷阱（2026-10-19 实测），补 `--quiet`。
- **P2 文字与结构优化**：修 5 处 typo（L3 括号全半宽混用、L35 缺空格、L42「存放」重复、L44 冒号后多空格、L199「按时定期」措辞）；目录结构树补 `AGENTS.md` / `CLAUDE.md`（符号链接）/ `.agents/memory/` / `log/` 四个子目录；「日志差集纪律」首条拆为 4 个子级；规则文件数改为指针化（不再硬编码 43，指向 README 表）。
- **自检**：`git diff --stat` 仅 `AGENTS.md` + `changelog.md` + 本轮 memory 日记三个文件；过期引用（784 / domain-distribution / branch 格式 / 43 条 / 134 条）grep 清零；README、skip-list、scripts、全部 yaml 未动。
- **Git 操作链**：动手前 `git fetch origin` + `origin/main...HEAD` 双向 `0 0` → 修订 → changelog 顶部追加 → 显式暂存 3 文件 → commit → push → 复核 `0 0`。

## 2026-10-19 漏网之鱼归类：极验验证码、微信支付、SchemaStore 等 5 域归档（automation 轮）

- **数据来源**：`log/clashx-meta-log/2026-10-18_08-09-12`（cp 只读复制自 `~/.config/clash.meta/logs/2026-10-18_08-09-12`，4 个日志文件，昨日日志；`log/clashx-meta-log/` 无上轮遗留存量）。
- **提取量**（结构化脚本，已过滤伪域名 3、探针 0、私有 IP 0）：候选 116（`match Match` 4 / `oc-cn-domain` 112），归并主域 25 + 公网裸 IP 1；skip-list 命中 `skip` 3（无主端点）、`manual` 7 行（映射 5 条目）。
- **查重**：25 主域 + IP `120.53.53.53` 喂 `check_coverage.py`（全走 stdin；实测 `-` 与位置参数混用会吞掉 stdin 输入）→ COVERED 19 / UNCOVERED 7（BRAND-ANCHOR 0）。
- **补录明细**（5 域、3 文件、4 个新分组）：
  - `geetest.com` + `geevisit.com` → `direct.yaml`「验证码服务 / 极验（2026-10-19 漏网之鱼补录）」组：极验（GeeTest）验证码 `api.geetest.com`/`static.geetest.com`（oc-cn-domain 走 DIRECT）；`api.geevisit.com` 为极验验证通信姊妹域（判据 2 同厂商兄弟域成组补录）；RDAP 佐证：geetest.com NS `NS3/NS4.DNSV5.COM`（腾讯 DNSPod）、geevisit.com NS `VIP3/VIP4.ALIDNS.COM`（阿里云 DNS），均国内注册。
  - `wechatpay.cn` → `wechat.yaml`「微信支付（2026-10-19 漏网之鱼补录）」组：子域 `gtimg.wechatpay.cn`（WeChat 进程，oc-cn-domain）；判据 5——品牌字面 wechat 在域内 + `wechat.yaml` 已落盘（同 `servicewechat.com` 先例）。
  - `schemastore.org` → `proxy.yaml`「漏网之鱼（2026-10-19 补录）开发者工具」组：`www.schemastore.org`（node 进程拉取 JSON Schema，开发工具链）；SchemaStore 开源项目海外服务，RDAP NS `ns01/ns02.one.com`（海外）。2026-10-11 轮曾留人工（无同厂商参照），本轮以域名语义 + 进程 + RDAP 补齐证据裁决归档。
  - `hasseg.org` → `proxy.yaml`「漏网之鱼（2026-10-19 补录）海外杂项」组：firefox 17 次高频访问、`match Match` 走代理；RDAP NS `ns1.your-server.de`/`ns.second-ns.com`（Hetzner）、DoH A 记录 `162.55.254.99`（Hetzner 段）、wayback 429 无快照；域名无品牌锚点，按海外杂项兜底归档。
- **未收录及原因**：
  - `www.z` / `www.zhipin`：WorkBuddy AI Helper 发起的截断伪域名（无有效 TLD），提取脚本过滤漏网、人工复核排除，不归类；已追加 skip-list（`skip` 模式）防下轮重复处理。
  - COVERED 19 项整批跳过（规则集先于本地 yaml 匹配，不代表规则缺失）：`bilibili.yaml` 7 主域（hdslb/bilibili/bilivideo.com/bilivideo.cn/biligame/biliimg/biliapi）、`direct.yaml` 5 主域（zhipin/bosszhipin/kanzhun/mountaintoys.cn/tsinghua.edu.cn）、`wechat.yaml` 5 主域（weixinbridge/qpic/qlogo/servicewechat/weixin）、`baidu.yaml`（baidu.com）、IP `120.53.53.53`（direct.yaml:275 IP-CIDR）。
  - 广告/追踪类子域不逐一判定（主域均已 COVERED）：`hm.baidu.com`、`badjs.weixinbridge.com`、`t.zhipin.com`/`z.zhipin.com`/`shink.zhipin.com`/`logapi.zhipin.com`/`apm-fe.zhipin.com`、`t.kanzhun.com` 等。
- **待人工确认**（skip-list `manual` 命中 7 行，映射 5 条目，连续挂起）：
  - `edu.ntp.org.cn`（Lark Helper ×22）、`cn.ntp.org.cn`（Lark Helper ×10）——`ntp.org.cn` 待人工；
  - `flow.logitech.io`（logioptionsplus_agent ×12）、`datapipeline.logitech.io`（×1）——`logitech.io` 无锚点厂商文件；
  - `updates.optionsplus.logitechg.com`（logioptionsplus_updater ×2）——`logitechg.com` 无锚点（Logitech G 系）；
  - `athena-api.oceanengine.com`（Lark Helper ×1）——`oceanengine.com` 无锚点；
  - `lf-rc1.yhgfb-cn-static.com`（Feishu ×1）——`yhgfb-cn-static.com` 待人工。
- **自检**：`find_duplicates.py` 跨文件重复 1 条（历史基线 `settings.crashlytics.com` direct/google，非本轮引入）；文件内重复 23 条全在 `config.yaml`（未跟踪的运行配置副本，策略组名/DNS 配置值自然重复，非规则重复；扫描文件数 42→43 系该副本新出现在仓库根）。**本轮新引入重复 0 项**。`yaml.safe_load` 校验通过：direct.yaml 243 条 / proxy.yaml 850 条 / wechat.yaml 8 条 payload。
- **AGENTS.md 同步延后**：`www.z` / `www.zhipin` 伪域名裁决已落 skip-list + changelog；AGENTS.md「已裁决结论」清单为受保护文件，同步留待交互式会话（第 0 节对齐检查）。
- Git：main 提交 `<hash>` → push → 同步 `0 0`。

## 2026-10-18 skill v2.7.0：AGENTS.md 清单同步机制重设计 + logitechg.com 补录 AGENTS/MEMORY 清单（main 直接提交，交互会话）

- **动机**：今晨 automation run（`8c566c0`）实测——AGENTS.md 是受保护 agent 指令文件，cron / automation 会话（无交互用户）中 patch 工具直接 BLOCKED（"requires approval but no interactive user or gateway is present"），「已裁决结论」清单与 skip-list 出现不一致遗留（`logitechg.com` 只进了 skip-list）。
- **设计变更（skill v2.6.0 → v2.7.0）**：
  - **skip-list 定位明确为已裁决项的运行时唯一数据源**（提取脚本只读它）；AGENTS.md「已裁决结论」清单与 `.agents/memory/MEMORY.md` 同构清单定位改为**人类可读快照**。
  - **AGENTS.md 清单同步划为交互式会话专属动作**：skill 第 0 节新增「skip-list ↔ AGENTS.md 清单对齐检查」（仅交互式会话执行，比对三处清单，不一致即补齐随本轮提交）；automation 轮禁止尝试写 AGENTS.md，新裁决项只落 skip-list + changelog 并标注「AGENTS.md 同步延后」，不算失败。
  - 环境坑三处记录（skill 第 15 节、AGENTS.md「常见坑」、MEMORY.md「环境坑」）：AGENTS.md 受保护、cron 不可写。
- **本轮落盘补录（上轮 `8c566c0` 遗留的同步项，本轮交互会话对齐完成）**：
  - AGENTS.md「已裁决结论」长期挂起清单补 `logitechg.com`（Logitech G 系，2026-10-18 裁决，同 `logitech.io`）；节头权威关系表述更新（skip-list 为运行时唯一数据源、清单为快照、同步职责划归交互式会话）。
  - `.agents/memory/MEMORY.md` 同构清单同补 `logitechg.com`；「环境坑」加 AGENTS.md 受保护条目。
  - `skip-list.txt` 头部权威关系注释更新（与新设计一致）。
- **hash 回填（顺延纪律执行）**：v2.6.0 条目 `<hash>` → `371593e`；上轮 logitechg 条目 `<hash>` → `8c566c0`。
- **自检**：本轮未编辑任何规则 yaml，无 `find_duplicates.py` / yaml 语法校验触发（两者仅在编辑规则 yaml 时必做）。
- Git：main 直接提交 `<hash>` → push → 同步 `0 0`。

## 2026-10-18 漏网之鱼处理：logitechg.com 留人工裁决 + skip-list/AGENTS.md 补同步（零补录轮）

- **数据来源**：`log/clashx-meta-log/2026-10-17_08-38-11`（仓库已有，4 个日志文件）。该文件夹为 2026-10-17（昨天）日志，上轮（v2.4.1 护栏）因 app 会话未结束留原地未归档，本轮作为「昨天」处理。
- **提取量**（结构化脚本 `extract_match_domains.py`，已过滤伪域名 12、探针 0、私有 IP 0）：
  - 候选 123（`match Match` 18 / `oc-cn-domain` 105）+ 公网裸 IP 1（`120.53.53.53`）。
  - skip-list 命中：`skip` 3（`hibchr.com`/`antpeak.com`/`zorvian.com` 无主端点）、`manual` 7 行映射 5 项（`ntp.org.cn` 2 子域 Lark Helper、`logitech.io` 2 子域 logioptionsplus_agent、`mdoelscope.ai` 仿冒、`oceanengine.com` Lark Helper、`yhgfb-cn-static.com` Feishu）。
  - 归并主域 32 个 + IP 1。
- **补录明细**：0 个（无新增规则）。32 主域 + 1 IP 经 `check_coverage.py` 判定全部 COVERED——命中 `bilibili.yaml`（hdslb.com/bilibili.com/bilivideo.com/bilivideo.cn/biligame.com/biliimg.com 6 主域）、`us-bank.yaml`（53.com/breadfinancial/capitalone/capitalone360/current/key/marcus/mtb/varomoney/wellsfargo/wf 11 个美国银行主域，进程均 `python3.13`）、`wechat.yaml`（qpic.cn/weixinbridge.com/servicewechat.com/wechat.com/qlogo.cn 5 主域）、`direct-ai.yaml`（sensenova.cn/sensecore.cn/sensecoreapi.cn 商汤系 3 主域）、`direct.yaml`（mountaintoys.cn/itdog.cn/rdap.org/verisign.com 4 主域 + IP `120.53.53.53/32`）、`baidu.yaml`（baidu.com）、`bytedance.yaml`（bytednsdoc.com）。规则集先于本地 yaml 匹配，COVERED 整批跳过，不代表规则缺失。
- **未收录及原因**：
  - **`logitechg.com`**（子域 `updates.optionsplus.logitechg.com`，进程 `logioptionsplus_updater` ×2）→ **留人工**。判据#5：品牌字面「logitech」在域内但**无 `logitech.yaml` 锚点文件**→「无锚点文件即新增厂商文件→一律留人工，即便品牌明确」（与既有 `logitech.io` 同属 Logitech 系挂起项）。`check_coverage` 判 UNCOVERED + BRAND-ANCHOR 0 印证库内无同标签锚点。此为上轮（2026-10-17 itdog 轮，commit `14c677c`）已裁决结论，当时未同步 skip-list，本轮补同步。
- **本轮变更**（非规则补录，为已裁决结论的数据化同步）：
  - `skip-list.txt` `# --- 长期挂起待人工 ---` 段：`logitech.io` 后补 `logitechg.com manual:无锚点厂商文件，留人工（Logitech G 系，与 logitech.io 同）`（机器可读映射，已裁决跳过项唯一数据源；下轮起 logitechg.com 不再进候选段）。
  - `AGENTS.md`「已裁决结论」长期挂起清单的 `logitechg.com` 同步：**被保护文件策略拦截**（AGENTS.md 为受保护 agent 指令文件，cron 无交互用户无法批准写入，patch 工具直接 BLOCKED），留待交互式会话补同步。skip-list 已先行落盘保证 automation 下轮不再重复出现该候选；AGENTS.md 与 skip-list 暂时相差此项，下次交互会话需补齐 `logitechg.com` 以恢复「两者须保持一致」。
- **待人工确认**：9 项（skip-list `manual` 全集）：`logitech.io`、`logitechg.com`（本轮新增同步）、`oceanengine.com`、`ntp.org.cn`、`yhgfb-cn-static.com`、`applogcdn.com`、`temu.com`、`photon.codes`、`mdoelscope.ai`（仿冒）。本轮 manual-review 命中 5 项（ntp.org.cn / logitech.io / mdoelscope.ai / oceanengine.com / yhgfb-cn-static.com），均为既有挂起项，无新增定案。
- **自检结果**：本轮未编辑任何 `.yaml` 规则文件，无 `find_duplicates.py` 重复检查触发、无 yaml 语法校验触发（两者仅在编辑规则 yaml 时必做）。本轮实际落盘变更仅 `skip-list.txt` + `changelog.md`（AGENTS.md 写入被拦截，见上「本轮变更」）。
- Git：main 直接提交 `8c566c0` → push（`371593e..8c566c0`）→ 同步 `0 0`。

## 2026-10-17 fill-domains-from-log skill v2.6.0：提取结构化 + check-coverage 规则级查重 + skip-list 数据化（main 直接提交）

- **动机**：评审 v2.5.0 后用户指示优化。三大短板：① 第 4 步查重是 `grep -l <域名> *.yaml` 子串匹配（`53.com` 误命中 `xxxx53.com`、漏品牌标签锚点）；② 已裁决跳过项散在 AGENTS.md / skill / changelog 三处，每轮人工排除 + 全量读 663 行 changelog 耗 context；③ 提取输出五段纯文本需 agent 二次加工，无私有 IP / 探针族 / skip-list 内置过滤，automation 空结果轮无收尾定义。
- **提取脚本重构**（`.agents/skills/fill-domains-from-log/scripts/extract_match_domains.py` → `scripts/extract-match-domains/`，git mv 保留历史，对齐仓库「每脚本一目录一 README」约定）：结构化输出六段（summary / domains 候选表 `域名|类别|次数|进程` / registrable 主域归并 / public-ips / manual-review / skipped）；内置过滤无 TLD 伪域名、探针族（dotnxdomain/dashnxdomain/starnxdomain、root-key-sentinel-*、wpad）、私有保留 IP 段（ipaddress is_private 系列判据）；新增 `--skip-list` 参数与主域归并（常见二级 TLD 取三级启发式）；修复 v1 process-hints 大小写与域名桶不一致的 bug；IPv6 目标剥方括号。
- **skip-list 数据化**（`scripts/extract-match-domains/skip-list.txt`，新增）：已裁决结论的机器可读映射，`skip` 模式 10 项（reject 上游已收录 7 + 无主端点 3）、`manual` 模式 8 项（长期挂起待人工含 mdoelscope.ai 仿冒域）。AGENTS.md「已裁决结论」仍为判据权威，两者须同步维护（新裁决落 changelog 时同步追加）。
- **新增 `scripts/check-coverage/check_coverage.py`**：YAML 规则级覆盖检查（行级正则解析与 find-duplicates 一致，无 pyyaml 依赖）——DOMAIN-SUFFIX 按自身+逐级父域判覆盖、DOMAIN 精确主机（判据 8 口径）、DOMAIN-KEYWORD 报告为弱证据不算覆盖、IP-CIDR 网段包含判断（判据 7）；未覆盖域名自动扫「品牌标签锚点」（判据 1 机器化，标签逐字符相同才命中，形近/转位天然不误报）；排除 reject.yaml；支持 argv/stdin/`--quiet`；退出码恒 0（查询工具非门禁）。附 README。
- **SKILL.md v2.5.0 → v2.6.0**：流程图与第 2/3/4 节改为脚本化流程；新增第 2b 节「空结果轮收尾」（无候选 → 无 changelog 无提交、照常归档、记 memory 一行）；第 4 步粗判表落盘 `log/.work/YYYY-MM-DD-draft.md` 支持中断续跑（第 11 步 push 后清理）；第 6 节新增代理 7893 可用性探测与降级（不通时待查项顺延下轮，不阻塞 automation）；第 9 节明确 DUPLICATES.md / duplicates.json 均已入库随 yaml 编辑提交；第 13 节改为「收尾核对与记忆」澄清与第 10/12 节职责边界；硬性约束新增「查重必须用 check_coverage 禁止回退 grep 子串匹配」「skip-list 为跳过项唯一数据源」「空结果轮按 2b 收尾」三条。
- **AGENTS.md 同步**：目录结构补 check-coverage 与 skill scripts 子目录；判据 1 注明 BRAND-ANCHOR 已机器化；「已裁决结论」头部加 skip-list 权威源指针与同步纪律；常用命令补 check_coverage.py；仓库状态「加文件前查重」改指 check_coverage；修正目录树中 duplicates.json「本地」为「入库」（实查 git ls-files 已跟踪）。
- **实测**（log/clashx-meta-log/2026-10-17_08-38-11，4 个日志文件）：提取 123 候选域（mm 18 / oc 105）+ 1 公网 IP，skip-list 命中 skip 3 / manual 7，伪域名过滤 12；registrable 段 32 个主域喂 check_coverage：31 COVERED（含命中文件与行号）、1 UNCOVERED（logitechg.com，确为挂起项）；BRAND-ANCHOR 验证 `hdslb.net`→`hdslb.com`、`qpic.com`→`qpic.cn` 正确命中，`mdoelscope.ai` 标签不同不误报；IP 判定 `120.53.53.53`、`17.57.0.147` 均正确判 COVERED。
- 本提交同时带上上轮 hash 回填（v2.5.0 条目 `<hash>` → `f39b892`）与当日 memory 更新。
- Git：main 直接提交 `371593e` → push → 同步 `0 0`。

## 2026-10-17 fill-domains-from-log skill v2.5.0：日志获取回退 cp + 只处理昨天（避免沙箱弹窗、支持 automation 全自动）（main 直接提交）

- 用户裁决：日志获取从移动制（v2.3.0–v2.4.1）**回退 cp 复制 + 只处理昨天**。原因：移动制 `mv` 源目录 `~/.config/clash.meta/logs` 每次触发沙箱授权弹窗（写/删系统配置目录），定时 automation 无人响应会卡死，违背全自动诉求；cp 只读源不弹窗（实测 `ls`/`diff`/`cp` 读 `~/.config` 均无弹窗，`mv`/`rm` 写删才弹）。
- **SKILL.md 改动（v2.4.1 → v2.5.0）**：
  - frontmatter description：移动制 → cp 复制昨天的日志（禁 mv/rm 源目录、支持 automation 全自动）。
  - 第 1 节重写：只处理昨天（当天不处理、更早留存）；`cp -R` 只读复制（禁 mv/rm 源目录，附沙箱弹窗理由）；优先用仓库已有昨天前缀文件夹（无则从源 cp，防 cp 套娃——目标同名跳过）。
  - 第 12 节归档：cp 模式下仓库副本是静态快照（cp 后不再增长）可直接归档；历史 mv 遗留仍在被写的文件夹才需 mtime 检查（v2.4.1 护栏降级为历史场景）。归档仍工作区内 mv，不碰 ~/.config。
  - 硬性约束新增「禁止 mv/rm 源目录 `~/.config/clash.meta/logs`（沙箱弹窗+automation 卡死），日志获取只用 cp 只读源；归档用工作区内 mv」。
  - 流程图第 1 步改「cp 复制昨天的」。
- **AGENTS.md 同步**：「日志差集纪律」首条改回 cp + 只昨天口径；「增量可能落在今日目录」改为「只处理昨天，当天日志留待次日 automation」。
- **MEMORY.md 同步**：日志差集纪律回退 cp + 只昨天（注明回退原因）；Skill 流程裁决追加 v2.5.0 条目（沙箱规则：读 `~/.config` 不弹窗，写/删才弹窗）。
- **遗留处理**：上轮（傍晚八 itdog 验证）mv 进仓库的 `2026-10-17_08-38-11`（今天日志、仍在被 mihomo 写）按新模式「只处理昨天」**本轮不处理**，留 `log/clashx-meta-log/` 原地待明日（10-18）automation 作为「昨天」处理；届时若仍被写（会话未重启）按 v2.4.1 护栏检查 mtime。
- Git：main 直接提交 `f39b892` → push（`a8019f4..f39b892`）→ 同步 `0 0`。

## 2026-10-17 fill-domains-from-log skill v2.4.1：归档护栏——app 会话未结束不归档（main 直接提交）

- 触发：v2.4.0 首次实跑（itdog.cn 轮，提交 `14c677c`）发现边界——被处理的日志文件夹 `2026-10-17_08-38-11` 在 `mv` 移入后仍被 ClashX Meta 内核（mihomo，PID 持有 fd 指向新路径）实时写入（core/mihomo 日志 mtime 17:51 持续更新、进程 `pgrep` 确认在运行）。此时归档会让后续写入落入 `log/.archive/`，污染「已处理完不再动」语义并使下轮 diff 找不到今日日志。
- 改动：skill 第 12 节新增护栏条款「仍在被写入的文件夹不归档」——ClashX Meta 进程在运行 + 日志 mtime 接近当前时间 → 留原地，待 app 重启生成新时间戳文件夹、该文件夹停止增长后再归档。检查方式 `pgrep -fl ClashX` + `ls -lT log/clashx-meta-log/<folder>/`。version v2.4.0 → v2.4.1。
- 本轮 itdog.cn 日志文件夹 `2026-10-17_08-38-11` 按此护栏**未归档**，留 `log/clashx-meta-log/` 原地待 app 重启后再归档。
- Git：main 直接提交 `a8019f4` → push（`14c677c..a8019f4`）→ 同步 `0 0`。

## 2026-10-17 漏网之鱼归类：itdog.cn 归入 direct.yaml（v2.4.0 自主裁决模式首次实跑，main 直接提交）

- **本轮为 fill-domains-from-log skill v2.4.0（自主裁决）首次实跑验证**：全程未向用户提问，归属由 agent 自主裁决 + RDAP/DoH 留痕。流程 `mv 移入 → 提取 → 查重 → 自主裁决 → DoH/dig → 落盘 → 自检` 跑通。
- 数据来源：`log/clashx-meta-log/2026-10-17_08-38-11`（今日目录，`mv` 移入；日志在移入时仍在实时追加，提取为当时快照）。`diff -rq` 源目录仅此一项「Only in 源目录」，无套娃风险。
- 提取量（去重后，已过滤伪域名）：
  - `match Match`：25 域名、0 裸 IP；归并主域后 17 个（`53.com`、`antpeak.com`、`breadfinancial.com`、`capitalone.com`、`current.com`、`logitech.io`、`logitechg.com`、`hibchr.com`、`key.com`、`marcus.com`、`mdoelscope.ai`、`mtb.com`、`rdap.org`、`verisign.com`、`varomoney.com`、`wellsfargo.com`、`zorvian.com`）。
  - `oc-cn-domain`：约 60 域名、1 裸 IP（`120.53.53.53`）；归并主域后约 20 个 + 1 IP。
- 补录明细（1 个）：
  - `DOMAIN-SUFFIX,itdog.cn` → `direct.yaml`「其他国内站点（2026-10-11 漏网之鱼补录）」分组。**判定依据**：rdap.org 对 .cn 无 RDAP 服务（404）；改用阿里 DoH + dig 查得 A 记录 `103.248.152.254`（国内段）+ CNAME `9u8gzsjm.yunzz.net`（国内解析服务）+ .cn TLD + ITDOG 测速站域名语义；按 AGENTS.md「国内经 RDAP/NS 确认 → direct.yaml」裁决。判据留痕：DoH/dig 实测 A 记录 + CNAME 链。
- 未收录及原因：
  - **已覆盖整批跳过**（规则集先于本地 yaml 匹配，不代表缺失）：`us-bank.yaml` 10 美国银行主域（`53.com`/`breadfinancial`/`capitalone`/`current`/`key`/`marcus`/`mtb`/`varomoney`/`wellsfargo`）、`bilibili.yaml` 6 bilibili 主域（`bilibili.com`/`biligame.com`/`hdslb.com`/`bilivideo.com`/`bilivideo.cn`）、`wechat.yaml` 4 微信主域（`weixinbridge.com`/`servicewechat.com`/`wechat.com`/`qlogo.cn`）、`direct-ai.yaml` 3 商汤主域（`sensenova.cn`/`sensecore.cn`/`sensecoreapi.cn`）、`direct.yaml` `mountaintoys.cn`+`120.53.53.53/32`+`rdap.org`+`verisign.com`、`baidu.yaml` `hm.baidu.com`、`bytedance.yaml` `bytednsdoc.com`。
  - **已裁决项跳过**（不查不收）：`antpeak.com`/`hibchr.com`/`zorvian.com`（无主端点）、`mdoelscope.ai`（仿冒域）、`logitech.io`/`ntp.org.cn`/`oceanengine.com`/`yhgfb-cn-static.com`（长期挂起待人工）。
  - **`logitechg.com`**：无 `logitech.yaml` 锚点文件，按判据#5「无锚点即新增厂商文件→留人工」跳过（与既有 `logitech.io` 同属 Logitech 系挂起项）。
  - **自主模式核实陷阱留痕**：`mmbiz.qpic.cn` 主域应为 `qpic.cn`（非 `qlogo.cn`），首轮归并时误并到 `qlogo.cn` 致漏查；精确 grep 后确认 `wechat.yaml:5` 已有 `DOMAIN-SUFFIX,qpic.cn` 覆盖，归入已覆盖跳过。**教训：归并主域须逐字符精确，`grep -l` 子串命中后必须回看命中行规则类型与主域字面。**
- 待人工确认：0 项。
- 自检结果：`find_duplicates.py` 跨文件重复 1（历史基线 `settings.crashlytics.com` direct/google，非本次引入）、文件内 0、**本次新引入 0 项**；`direct.yaml` payload 数 241、`yaml.safe_load` 通过。
- Git：main 直接提交 `14c677c` → push（`bc9927c..14c677c`）→ 同步 `0 0`。

## 2026-10-17 AGENTS.md 同步日志移动制 + fill-domains-from-log skill v2.4.0：归属判定改自主裁决（main 直接提交）

- 用户裁决两项：① 同步 AGENTS.md「日志差集纪律」为移动制口径；② skill 入库 yaml 判定改 agent **自主裁决**，不再经用户确认。
- **AGENTS.md 改动**（「日志差集纪律」节）：首条 `cp -R` 只增不删 → `mv` 移动制（含 mv 套娃防护 + 归档至 `log/.archive/`）；「不能只 cp」→「不能只移入」；注明旧 cp 残留副本当日已由用户清理完毕。
- **SKILL.md 重构（v2.3.0 → v2.4.0）**——取消 review 关卡，归属判定全程自主：
  - frontmatter description：「向用户提问确认归属」→「自主裁决归属（证据不足时自主调用 RDAP/DoH）」。
  - 流程图第 5 步：`AskUserQuestion 交用户裁决（review）` → `自主裁决归属（证据足直接定；不足进 6）`；去掉用户确认分支。
  - 第 5 节重写为「自主裁决归属（留痕可追溯）」：证据充分直接定、证据不足进第 6 节、已裁决项跳过、无主端点兜底不归类、杂项按国内/海外兜底；**留痕要求**（判据条号/进程/RDAP 写 changelog）作为自主模式唯一可追溯手段；保留用户主动介入通道但默认不问。
  - 第 6 节前置条件：「用户已表示无法确定」→「自主判定证据不足项」；查询结果据以定夺不再回问用户；无主端点默认不归类记「待人工」。
  - 第 7 节前提 + 标题：「按用户确认结论执行」→「按自主裁决结论执行」。
  - 第 4 节末「进入第 5 步提问」→「进入第 6 节 RDAP」；进程粗判中浏览器进程「归属必须由用户确认」→「由第 5/6 步自主裁决」。
  - 硬性约束删除「禁止用户确认前落盘」「禁止跳过提问」两条；新增「自主裁决须留痕」「第 4 步禁外部查询、查询集中第 6 节」；「用户明确给归属以用户为准」→「用户主动介入以用户为准、默认不主动问」。
  - 第 1 节历史遗留：注明旧 cp 残留副本当日已清理。
  - changelog 模板「用户判定不归类」→「自主裁决不归类」。
- **MEMORY.md 同步**：日志差集纪律备注改为「AGENTS.md 已同步」；新增「Skill 流程裁决」节记录自主裁决裁决与留痕要求。
- 验证：SKILL.md 全文 grep `用户|AskUserQuestion|review|确认归属|提问` 残留引用均已收敛为自主口径或用户主动介入通道；章节编号 0–15 连续。
- Git：main 直接提交 `bc9927c` → push（`5514a20..bc9927c`）→ 同步 `0 0`。

## 2026-10-17 fill-domains-from-log skill v2.3.0：日志获取改为移动制 + 处理完成归档（main 直接提交）

- 用户裁决：日志流转从「`cp -R` 复制、源目录保留」改为**移动制**——源目录 `~/.config/clash.meta/logs` 的日志**移入** `log/clashx-meta-log/`，本轮分析全部完成（push + 同步 0 0）后再把已处理日志移入同级的 `log/.archive/`。
- SKILL.md 变更明细（v2.2.0 → v2.3.0）：
  - **第 1 节重写**：`mv` 移入替代 `cp -R`；新增 **mv 套娃坑**（目标侧存在同名文件夹时 `mv` 会把源塞进目标内部而不报错，须先 `diff -rq` 比对、只移「Only in 源目录」项）；历史 cp 时代的源目录残留同名旧副本**不主动删除**（破坏性操作，清理由用户裁决）；`log/clashx-meta-log/` 未归档存量（上轮遗留 / 本轮移入）直接纳入提取范围。
  - **新增第 12 节「归档已处理日志」**：push + 0 0 后 `mkdir -p log/.archive` 并移入本轮已处理文件夹；未定案（留待人工）的留在原地，待后续轮次处理完再归档；归档情况记入当日 memory。
  - 流程图新增第 12 步；原 12/13/14 节顺延为 13/14/15，全部交叉引用同步更新（第 6/9 节「见第 14 节」→ 第 15 节，第 10 节「见第 12 节」→ 第 13 节）。
  - 硬性约束新增「禁止跳过日志归档」；环境坑新增 mv 套娃条目；frontmatter description 补移动制语义。
- 连带更新：`.agents/memory/MEMORY.md`「日志差集纪律」首条改为移动制口径。**遗留未同步项**：`AGENTS.md`「日志差集纪律」仍为旧 `cp -R` 口径，与 skill 新流程冲突，本轮未动（用户未授权改 AGENTS.md），待用户裁决是否同步。
- 验证：SKILL.md 全文通读复核，章节编号 0–15 连续、交叉引用全部指向正确。
- Git：main 直接提交 `5514a20` → push（`124486d..5514a20`）→ 同步 `0 0`。

## 2026-10-17 移除远程误入库的 .omc/ 会话文件（main 直接提交）

- 用户裁决：处理掉远程的 `.omc/`。核查：git 索引跟踪着 `.omc/sessions/` 下 **49 个 session JSON**（`git ls-files .omc/` 实查；系早期误提交——`.gitignore` 早已含 `.omc/`，但对已跟踪文件不生效，故一直留在库中）。本地磁盘 `.omc/`（`project-memory.json`、`sessions/`、`state/`）为 OMC 工具运行数据，**全部保留不动**。
- 操作：`git rm -r --cached .omc/` 仅从 git 索引移除（不碰磁盘），配合既有 `.gitignore` 规则此后不再被跟踪；远程下一次 push 后即从仓库消失。
- 流程确认（用户当日明确）：**涉及 changelog.md 的提交一律先写 changelog.md 后 commit**，changelog 变更与业务改动同一提交入库；提交后回填 hash 产生的未暂存改动顺延至下轮提交。
- Git：main 直接提交 `124486d` → push（`54ae7f9..124486d`）→ 同步 `0 0`；`git ls-tree origin/main .omc/` 确认远程已清零，本地磁盘 `.omc/` 完好。

## 2026-10-17 纳入跟踪 .agents/、AGENTS.md、CLAUDE.md、changelog.md、duplicates.json（main 直接提交）

- 用户裁决：`.agents/` 应跟踪、`.omc/` 不跟踪（后者本就被 .gitignore 忽略，维持现状零动作）；`AGENTS.md`、`CLAUDE.md`、`changelog.md`、`scripts/find-duplicates/duplicates.json` 加入跟踪。
- 入库内容核查：`.agents/` 共 20 个文件（项目 skill `fill-domains-from-log`（SKILL.md + extract_match_domains.py）、项目记忆 11 个日度日志 + MEMORY.md、自动化运行契约 memory.md），grep 扫描无 token / key / password 等敏感信息；4 个 `.DS_Store` 被全局 gitignore 挡住未混入。`CLAUDE.md` 以指向 `AGENTS.md` 的符号链接形式跟踪。`duplicates.json` 现仅 118K（脚本已排除 reject.yaml，远小于 2026-09-29 取消跟踪时的约 17MB，无体积顾虑）。
- **连锁更新「未跟踪、不进提交」过期表述**（changelog 入库直接影响下轮提交流程）：
  - `AGENTS.md` 6 处：目录结构图 `.agents/skills/` 标注、changelog 编写约束导语、常用命令 duplicates.json 标注、Git 工作流两条 changelog 表述、末尾跟踪状态附注。
  - `fill-domains-from-log` SKILL.md 3 处：第 4 节读 changelog、第 10 节「先写 changelog + git add 示例加入 changelog.md」、第 12 节残留的「push 后补写」旧流程改为与第 10 步一致。
  - 自动化运行契约（`.agents/memory/automations/.../memory.md`）1 处：暂存清单须包含 `changelog.md`。
  - 新纪律：**changelog.md 变更随对应提交一并入库，不再存在「本地独享账本」**。
- 历史日志中的「未跟踪」表述系当时事实，不回溯修改。
- Git：main 直接提交 `54ae7f9` → push（`5c3b85d..54ae7f9`）→ 同步 `0 0`。

## 2026-10-17 清理误入库 pyc 缓存并忽略 __pycache__/（main 直接提交）

- 触发：用户要求按目录现状提交。核查发现两类情况——`scripts/__pycache__/merge_reject_from_loyalsoldier.cpython-314.pyc` 为**历史误提交入库**的编译缓存（上一轮目录重构清理时已物理删除，删除待提交）；三个 `scripts/*/__pycache__/` 为上轮 `py_compile` 验证新生成的本地缓存。
- 改动：提交 pyc 删除；`.gitignore` 追加 `__pycache__/` 防再犯（有误入库先例，风险真实）。**坑：原 `.gitignore` 末行 `log/` 无换行符，直接 `>>` 追加会拼成 `log/__pycache__/` 一行**，已重写文件修正。
- 顺手清理三个新生成的 `__pycache__/`（untracked，直接删除）。
- **未提交项（按既有裁决保持本地未跟踪）**：`.agents/`、`AGENTS.md`、`CLAUDE.md`、`changelog.md`、`scripts/find-duplicates/duplicates.json`——是否入库由用户后续明确决定。
- Git：main 直接提交 `5c3b85d` → push（`55ad1e0..5c3b85d`）→ 同步 `0 0`。

## 2026-10-17 scripts/ 目录层级重构：脚本迁入独立子目录并适配全部引用（main 直接提交）

- 背景：用户将平铺的三个维护脚本迁入独立子目录（`scripts/find-duplicates/`、`scripts/merge-reject-from-loyalsoldier/`、`scripts/normalize-yaml-comments/`），删除旧总版 `scripts/README.md`。本次完成全部连锁适配。
- 脚本调整（`find_duplicates.py`）：扫描根从 `Path('.')`（依赖 cwd 为仓库根）改为锚定脚本位置向上两级（仓库根），**任意目录可运行**；报告内文件路径改为输出 `relative_to(root)` 相对路径，避免绝对路径（含本机用户名）混入入库的 `DUPLICATES.md`。`merge_reject_from_loyalsoldier.py` 与 `normalize_yaml_comments.py` 仍依赖 cwd（仓库根执行），未改。
- workflow 适配：`auto-merge-reject.yml` 脚本调用路径更新为 `scripts/merge-reject-from-loyalsoldier/merge_reject_from_loyalsoldier.py`（不改则次日 00:20 UTC 定时任务必失败）。
- 引用同步：`fill-domains-from-log` skill（第 9/10/14 节脚本与报告路径、第 7 节占位文件清单更新为「空壳已清零」口径）、`AGENTS.md`（目录结构图、文件分类规则中 workflow 调用路径、常用命令、自检闭环、Git 工作流附注，共 6 处）。两者均为未跟踪本地文件，不进提交。
- **README 事故修正**：用户重写的三个子目录 README 内容全部错乱——`find-duplicates/README.md` 实为 OpenHue 灯光控制文档、`normalize-yaml-comments/README.md` 实为智能家居 skill frontmatter 模板、`merge-reject-from-loyalsoldier/README.md` 实为旧总版 `scripts/README.md` 原文（「本目录」语义失效、`../reject.yaml` 等相对链接自新位置全部指错）。本次按「每脚本一份独立 README」重写，内容以旧总 README 文字与脚本源码为准。
- 附带清理：删除遗留缓存 `scripts/__pycache__/`（对应已迁移脚本的旧 pyc）。
- 验证：三个脚本 `py_compile` 通过；`find_duplicates.py` 新逻辑自 `/tmp` 运行成功，`DUPLICATES.md` 与迁移前报告**逐字节一致**（跨文件重复 1 项 = `settings.crashlytics.com` direct/google 历史基线、文件内 0 项，本次未引入新增重复，退出码 1 系历史基线所致）；全库 grep 确认旧路径引用仅剩 changelog 历史条目（历史账本不改写）。
- Git：main 直接提交 `55ad1e0` → push（`c349502..55ad1e0`）→ 同步 `0 0`。

## 2026-10-17 scripts/README.md：修正 duplicates.json 跟踪状态描述（main 直接提交）

- 背景：当日 `.gitignore` 精简移除了 `scripts/duplicates.json` 的忽略项（该文件自始至终未纳入 git 跟踪），`scripts/README.md` 仍称其「已加入 `.gitignore`」，本次改为「未纳入 git 跟踪」。
- 同日用户裁决**取消分支制度**：所有改动直接在 main 上修改、提交、推送，本地仅保留 main（`feature/workbuddy-add-log-domain` 删除前已验证与 `origin/main` 双向 `0 0`）；「动手前 / 提交前检查本地与远程一致」约束保留并强化。AGENTS.md、fill-domains-from-log skill（v2.1.0 → v2.2.0）、自动化运行契约已同步更新——均为未跟踪本地文件，不影响本提交。
- Git：main 直接提交 `c349502` → push（`4946c64..c349502`）→ 同步 `0 0`。

## 2026-10-17 .gitignore：精简忽略规则（feature/gitignore-trim → 4946c64）

- 需求：用户手动修改 `.gitignore`，要求与远程同步。
- 改动：移除 5 项忽略规则——`.agents/`、`AGENTS.md`、`CLAUDE.md`、`changelog.md`、`scripts/duplicates.json`（连同 duplicates.json 的注释行一并删除），`log/` 移至末行；保留 `.claude/`、`.omc/`、`.trae/`、`.workbuddy-ai/`、`.workbuddy/`、`.codebuddy/`、`log/`。
- **本次仅提交 `.gitignore` 本身**。被取消忽略的文件（`.agents/`、`AGENTS.md`、`CLAUDE.md`、`changelog.md`、`scripts/duplicates.json`）**仍未纳入 git 跟踪**，是否入库由用户后续决定；工作区另有两个与本次无关的未跟踪目录 `scripts/find-duplicates/`、`scripts/normalize-yaml-comments/`（仅含 README），未做任何处理。
- 影响提示：`.agents/` 取消忽略后，项目记忆（`.agents/memory/`）与项目 skill 不再受 ignore 保护——今后若误用 `git add -A` 会一并带入暂存区，必须坚守「显式列文件、禁止批量跟踪」纪律。
- Git：feature/gitignore-trim 提交 `6d92ece` → `--no-ff` 合并回 main（`4946c64`）→ push（`1135d54..4946c64`）→ 同步 `0 0` → 工作分支 ff 对齐 → 删临时分支。

## 2026-10-17 steam.yaml：补录 4 个 Steam 常用域名，全库空壳文件清零（feature/steam-domains → 1135d54）

- 需求：用户问还有哪些 yaml 暂时为空、补充常见域名。全库扫描 43 个文件，**仅 `steam.yaml` 一个空壳**（paypal.yaml 已删、xhs.yaml 已有 `zztfly.com`），其余 42 个均有真实规则。
- 收录 4 条：`steampowered.com`（商店/账户/API）、`steamcommunity.com`（社区/市场）、`steamstatic.com`（静态资源/下载 CDN）、`steamchina.com`（蒸汽平台）。
- 核验：DoH 确认；`steamstatic.com` apex 无 A 记录属 CDN 域名正常形态，子域 `cdn.akamai` / `community.akamai` / `cdn.cloudflare.steamstatic.com` 均确认在用（Akamai），`DOMAIN-SUFFIX` 可完整覆盖。
- 未收录及原因：`steamdeck.com`（硬件产品页，非平台常用路径）、`valvesoftware.com`（Valve 官网，非 Steam 平台必需）、`steamserver.net` / `steamusercontent.com`（NOERROR 但无 A 记录、无子域使用证据）、`st.dl.bscstorage.net`（**疑蒸汽平台国内下载 CDN，但 RDAP 显示阿里云注册、无 Valve 归属直接证据，按仓库纪律留待人工确认——用户如可从实际使用确认，下轮补录**）。
- 按约定同步 README 规则文件表：steam 描述「Steam 游戏平台（待补充）」→「Steam 游戏平台（商店、社区、下载 CDN、蒸汽平台）」。
- 重复检查：文件内 0；跨文件仅剩历史基线 `settings.crashlytics.com`（direct/google）。
- Git：feature/steam-domains 提交 `21a6697` → `--no-ff` 合并回 main（`1135d54`）→ push（`af087a7..1135d54`）→ 同步 `0 0` → 工作分支 ff 对齐 → 删临时分支。

## 2026-10-17 README：「项目速览」瘦身降重（用户确认方案一，feature/readme-summary-slim → af087a7）

- 用户质疑「项目速览」是否应与前文重复。经逐项比对确认重复度约八成（12 条陈述中 11 条前文已有），呈报两个方案，用户选方案一（瘦身）。
- 改动：定位句删完整 jsDelivr URL 模式（改为指向「引用方式」）、软件枚举 5 个全举改为「支持 rule-provider 的主流 Clash 系软件（举例 3 个）」；核心事实 5 条并 4 条——「规则形态」与「兜底不漏」合并并指向「配置示例」，「更新机制」改「持续维护」并删去 interval 86400 具体值（前文示例注释与 Q2 已有，数字多头维护易漂移）。
- 保留：定位句、数据来源方法论、reject.yaml 每日自动合并（全文独家信息）、边界声明、适用人群。重复度降至约四成。
- Git：feature/readme-summary-slim 提交 `3d4c6ca` → `--no-ff` 合并回 main（`af087a7`）→ push（`62b177e..af087a7`）→ 同步 `0 0` → 工作分支 ff 对齐 → 删临时分支。
- **方法论沉淀（2026-10-17）**：面向 SEO/AI 的摘要板块，正确姿势是「压缩重述 + 独家事实 + 指针」，不是照搬正文；易漂移的数字（文件数、interval）只在一处出现，其余用指针。

## 2026-10-17 README：D 组小优化 + 文末新增 SEO「关键词」「项目速览」板块（feature/readme-d-and-seo → 62b177e）

- 用户先期只确认了 A+B，本轮补选 D 组，并要求在稳定末尾添加 SEO 关键词提升搜索权重、着重增加能让 AI 采信的内容。
- D 组三项：导语去重（不再与标题重复「互联网域名规则集」，改强调域名来自真实访问请求）；配置示例引导句理顺（「让 Google 走『Google』策略组代理访问，中国流量直连，其余兜底」）；付费代写说明从配置示例中间移至「常见问题」之后，不再打断教学流。
- 文末新增两板块（位于「反馈」之后的稳定位置）：
  - **关键词**：36 个中文词 + 4 个英文词，覆盖软件名（Clash / mihomo / OpenClash / ClashX Meta / Clash Verge / Clash for Android / Stash / Shadowrocket / Surge）、规则形态（rule-provider / RULE-SET / 规则订阅 / 精准分流）、服务类别（Google / ChatGPT / OpenAI / YouTube / Telegram / TikTok / Netflix / GitHub / 券商 / 银行 / 广告过滤）。
  - **项目速览**：面向搜索引擎与 AI 采信的事实块——项目定位、jsDelivr CDN 分发方式与 URL 模式、规则形态（DOMAIN-SUFFIX + RULE-SET 命中即停）、MATCH 兜底机制、更新机制（interval 86400、reject.yaml 每日自动合并）、边界声明（不提供节点与机场）。**所有陈述均为可核实事实**（40 余个文件、每日自动合并等与仓库实际一致），未使用夸张宣传语，这是 AI 采信的关键。
- 校验：配置示例 yaml 块 safe_load 通过；板块顺序核对（…常见问题 → 反馈 → 关键词 → 项目速览）；顺手补齐文件末尾换行。
- Git：feature/readme-d-and-seo 提交 `c001df7` → `--no-ff` 合并回 main（`62b177e`）→ push（`98d9271..62b177e`）→ 同步 `0 0` → 工作分支 ff 对齐 → 删临时分支。
- **至此 2026-10-17 README 五轮改动（配置示例重写 → 新增第四步 → 用户手动重构原样提交 → A+B 修正 → D+SEO）全部完成，C 组（两条 FAQ 恢复）仍挂起未动；其后「项目速览」瘦身一轮见上方条目。**

## 2026-10-17 README 审查修正：笔误与表述问题（用户确认 A+B 两组，feature/readme-review-fixes → 98d9271）

- 应用户要求先审查 README 再确认修改。审查结论：整体骨架良好，无伤筋络骨问题；同时核实 43 个 yaml 文件与表格 43 行一一对应、us-bank/hk-broker/us-broker 描述与内容相符、steam「待补充」准确、xhs.yaml 已有真实内容（`zztfly.com`）。
- 用户确认修改 A（笔误与空格）+ B（表述准确性）两组，C（恢复两条 FAQ）与 D（小优化）明确不动：
  - A：「（通常叫 `config.yaml`）**打**，」去多字、「包含以下 4 类内容组成」改通顺；「比对google」「把facebook.com」补空格；「无需Fork」「设置reject」补空格；付费代写段 `config.yaml` / Issues 空格统一。
  - B：例 3 标题去掉残留「—— 落到第 3 条」；「加一条规则即可」改为两步准确说法（rule-providers 加规则集 + rules 加 `RULE-SET` 行）；tencent.yaml 表格描述「腾讯 / 微信」→「腾讯（QQ、腾讯云等）」（已核实该文件无任何 weixin/wechat 域名，与 wechat.yaml 行矛盾）。
- 校验：配置示例 yaml 块 `yaml.safe_load` 仍通过；diff 仅 9 行替换、无附带改动。
- Git：feature/readme-review-fixes 提交 `98c6916` → `--no-ff` 合并回 main（`98d9271`）→ push（`6add732..98d9271`）→ 同步 `0 0` → 工作分支 ff 对齐 → 删临时分支。
- **仍挂起（用户未选，勿擅自动）**：两条 FAQ（配置粘到哪 / 追加规则集示例）未恢复；L100 句式杂糅、L3 与标题重复「互联网域名规则集」、付费代写说明位置，均维持原样。

## 2026-10-17 us-bank.yaml：补录 52 个常见知名美国银行域名，替换空占位（feature/us-bank-domains → 6add732）

- 需求：用户要求把常见知名的美国地区银行域名加入 us-bank。该文件为 10-17 当日新出现的占位文件（创建动作未单独记入 changelog；10-16 及以前全库为 42 个 yaml，10-17 审查修正时已为 43 个），原文件仅有 `# === 银行 ===` 占位注释、零规则。
- 补录 52 条（均 `DOMAIN-SUFFIX`，分三组）：
  - **全国性大行 14**：chase / jpmorgan / jpmorganchase、bankofamerica / bofa、wellsfargo / wf、citi / citibank / citibankonline、usbank、capitalone / capitalone360、tdbank。
  - **大型地区银行 26**：pnc、truist、53.com（Fifth Third）、regions、key（KeyBank）、huntington、mtb（M&T）、citizensbank、comerica、zionsbank、eastwestbank、santanderbank、popular、firsthorizon、synovus、websterbank、frostbank、arvest、umb、associatedbank、wintrust、cadencebank、southstatebank、trustmark、oldnational、westernalliancebank。
  - **知名线上银行 12**：ally、discover / discoverbank、chime、sofi、marcus（Goldman Sachs）、synchrony / synchronybank、breadfinancial、axosbank、varomoney、current。
- 核验：52 个域名全部经 DoH（走代理）确认有 A 记录；另对 current / wf / capitalone360 / varomoney / breadfinancial 拉首页标题确认身份（53.com / key.com / marcus.com 因反爬未取到标题，域名归属明确）。
- 查重：全库 grep 无冲突——us-broker.yaml 已有 schwab / ibkr / firstrade（券商归券商，未重复收录）；us-payment.yaml 仅 PayPal / Wise。find_duplicates.py：文件内重复 0；跨文件仅剩历史基线 `settings.crashlytics.com`（direct/google，非本次引入）。yaml.safe_load 通过。
- **顺带解决一处历史遗留**：上午用户把 README 的 us-bank 描述改为「美国银行，建议优先直连」时文件还是空占位、名不副实；本次补录后该描述与实际内容一致。
- Git：feature/us-bank-domains 提交 `ea16dc3` → `--no-ff` 合并回 main（`6add732`）→ push（`5eb1d37..6add732`）→ 同步 `0 0` → 工作树切回 feature/workbuddy-add-log-domain 并 ff 对齐 → 删临时分支。

## 2026-10-17 README 文档重构（用户手动编辑，经 feature/readme-manual-update 合入 main）

- 背景：用户手动更新 README 后未提交即认为已 push；实际改动停留在本地工作树（`M README.md`）。本次将其**原样提交**（Agent 未做内容改动），并按分支规则合入 main（提交 `d1aca40` → merge `5eb1d37`，已推送，同步 `0 0`）。
- 内容变更：标题/导语改写；Star 引导移至支持软件列表后并重写、新增付费代写个性化配置说明（不提供节点/机场订阅）；「使用建议」移至规则文件表之后；hk-broker 描述改「港股券商，建议使用代理」（与文件内长桥/uSMART 实际内容相符，旧描述里的 TradingView/IBKR 并不在文件中）；us-bank 描述改「美国银行，建议优先直连」；「配置示例」去掉步骤编号/路径图/汇总表改为连贯叙述；「常见问题」独立成顶级章节（保留 3 条，去掉「配置粘到哪」与「追加规则集」两条）。
- **待用户确认的遗留问题（未改动）**：① `us-bank.yaml` 仍为空占位文件（无任何规则），「建议优先直连」描述与实际内容不符；② 新文案有几处笔误——「（通常叫 `config.yaml`）打，」多了个「打」、「包含以下 4 类内容组成」搭配不当、「比对google 规则集」「把facebook.com 解析成」缺空格。

## 2026-10-17 漏网之鱼归类：doubaocdn.com / bytednsdoc.com 归入 bytedance.yaml、wechat.com 归入 wechat.yaml（自动化运行，第 11 次）

- 数据来源：`log/clashx-meta-log/2026-10-16_19-43-14`（昨日新增目录）、`log/clashx-meta-log/2026-10-16_08-15-39`（昨日目录源端当日续写，新增 3 个 core 文件，已 `cp -R` 只增不删同步）、`log/clashx-meta-log/2026-10-17_08-38-11`（今日目录，上轮未入库）。
- 提取量：`2026-10-16_19-43-14` → `match Match` 域名 102 个 + 裸 IP 2 个（`1.1.1.1` / `8.8.8.8`，`dns.yaml` 已覆盖）；`oc-cn-domain` 域名 24 个 + 裸 IP 1 个（`120.53.53.53`，已覆盖）。`2026-10-17_08-38-11` → `match Match` 域名 6 个；`oc-cn-domain` 域名 37 个 + 裸 IP 1 个。`2026-10-16_08-15-39` 增量 core（`15-16-40` / `15-16-55` / `18-36-09`）→ `match Match` 新增 2 个（`app.photon.codes` / `spectrum.photon.codes`），其余为已处理内容重提取。
- 补录 3 项（提交 `4baebfb` → main merge `49934ad`，已推送，同步 `0 0`）：
  - `bytedance.yaml`「字节系 CDN / 配置」组 +`DOMAIN-SUFFIX,doubaocdn.com`。源 `lf5/lf11/lf26-action-hub-sign.doubaocdn.com`（进程 `Feishu`）。依据：同文件已有 `doubao.com`（品牌锚点）+ 同组已有 `volces.com` 与 `volccdn.com` 的「品牌 + cdn」成组先例，构成零歧义兄弟域。
  - `bytedance.yaml` 同组 +`DOMAIN-SUFFIX,bytednsdoc.com`。源 `lf3-static.bytednsdoc.com`（进程 `Trae CN Helper`）。依据：`byte*` 命名族已覆盖 byteimg / bytetos / byteacctimg / bytedanceapi / bytescm / bytetcc，叠加字节系进程证据，同 `bytescm.com` 判定路径。
  - `wechat.yaml`「微信主域」组 +`DOMAIN-SUFFIX,wechat.com`。源 `mmhead.c2c.wechat.com`（进程 `WeChat`）。依据：品牌字面 `wechat` 在域内 + `wechat.yaml` 已为落盘锚点文件，同 2026-10-15 `servicewechat.com` 判定路径。
- 待人工确认 9 项（未落盘：8 个存疑域名 + 1 个广告/追踪批次，均无「已覆盖主域/厂商锚点」可作参照）：
  - `logitech.io`（`datapipeline.` / `flow.`，`logioptionsplus_agent`，连续第三轮遗留，本仓库无 Logitech 锚点，建 `logitech.yaml` 属新增厂商文件）
  - `oceanengine.com`（`athena-api.`，`Lark Helper`，**连续第七轮遗留**，巨量引擎广告域，无覆盖锚点）
  - `ntp.org.cn`（`cn.` / `edu.`，`Lark Helper`，运营方需外部知识确认）
  - `yhgfb-cn-static.com`（`lf-rc1.`，`Feishu`，域内无字节/飞书品牌标识，不匹配 `byte*` 族）
  - `applogcdn.com`（`lf-static.applogcdn.com`，新出现，无品牌标识亦无既有命名族）
  - `photon.codes`（`app.` / `spectrum.`，`curl`，本轮新增，无产品指向）
  - `temu.com`（`www.`，Chrome Helper，跨境电商，无覆盖锚点）
  - `mdoelscope.ai`（与已覆盖 `modelscope.ai` 仅字母转位之差，疑似错拼/仿冒域，**不是 TLD 变体**，维持不得补录）
  - 广告/追踪类约 45 个主域（`rfihub.com` / `appier.net` / `tribalfusion.com` / `travelaudience.com` / `applovin.com` / `outbrain.com` / `contextweb.com` / `statcounter.com` / `adform.net` / `quantserve.com` / `criteo.com` / `agkn.com` / `dotomi.com` / `adsrvr.org` / `bidr.io` / `inmobi.com` / `mookie1.com` / `moloco.com` / `pacvue.com` / `taboola.com` / `teads.tv` / `mathtag.com` / `stackadapt.com` / `simpli.fi` / `bidswitch.net` / `everesttech.net` / `ipredictive.com` / `onetag-sys.com` 等）—— 按约定归 `reject.yaml` 上游维护，**禁止本地编辑该文件，故本轮未做核对**，仅记录不落盘。
- 整批跳过：`antpeak.com` / `hibchr.com` / `zorvian.com`（用户已判「无主端点，不归类」）；`etahub.com` / `static.cloudflareinsights.com` / `clarity.ms` 系（changelog 已登记 reject 上游收录）；`.dotnxdomain.net` / `.dashnxdomain.net` / `.starnxdomain.net`（DNSSEC/DoH 连通性探针伪域名，同 `wpad`）；bilibili 系（`bilibili.com` / `hdslb.com` / `bilivideo.com` / `bilivideo.cn` / `mcdn.bilivideo.cn` / `biligame.com`）；微信系（`weixin.com` / `weixinbridge.com` / `qpic.cn` / `qlogo.cn` / `servicewechat.com`）；`mountaintoys.cn` / `jsdelivr.net`；裸 IP `120.53.53.53`（direct.yaml 中国移动组）、`1.1.1.1` / `8.8.8.8`（`dns.yaml`）。
- 自检：`find_duplicates.py` 跨文件重复 1 项（`settings.crashlytics.com` direct/google 历史基线）、文件内 0 项，新增 0；`bytedance.yaml`（payload 23）/ `wechat.yaml`（payload 7）`yaml.safe_load` 通过。
- Git：`feature/workbuddy-add-log-domain` 提交 `4baebfb` → `--no-ff` 合并 `49934ad` → push（`dd57903..49934ad`）→ `0	0` → feature 已 ff 对齐 main。

## 2026-10-17 README「配置示例」新增第四步：三次访问的流量路径走一遍（首个走分支规则的改动）

- 需求：在「配置示例」结尾以 `google.com` / `baidu.com` / `facebook.com` 为例，分别对应 rules 的 `RULE-SET,google` / `GEOIP,CN` / `MATCH`，解释具体请求流量路径，给读者直观了解。
- 内容：新增「第四步：看懂一次访问是怎么'走'的」——先重申「命中即停」，再三个示例各按「发起请求 → 规则比对 → 命中即停 → 流量走向」四步分解并配单行路径图（google.com → Google 策略组 → 机场节点；baidu.com → IP 属中国 → DIRECT 直连；facebook.com → 前两条未命中 → MATCH,PROXY 兜底），末尾一张三网站对照表；并说明 facebook.com 走兜底是因最简配置只引用 google.yaml，引导按 Q3 追加规则集。
- 校验：板块内 3 个 yaml 代码块均 `yaml.safe_load` 通过；第四步引用的 rules 与主示例完全一致。
- Git：**首次按当日新规则（任何改动走分支再进 main）执行**——从 main 切 `feature/readme-traffic-path`（提交 `ba32d75`）→ `--no-ff` 合并回 main（`a831088`）→ push（`c33df9d..a831088`）→ 同步 `0 0` → 工作树切回 `feature/workbuddy-add-log-domain` 并 ff 对齐 → 删除已合并的临时分支。

## 2026-10-17 README「配置示例」板块重写为小白友好版（当时直接提交 main，当日即修订为必须走分支）

- 动机：原「配置示例」只有一份裸 YAML，且注释存在多处错漏，网络小白 / 代理软件小白难以读懂。
- 改动内容：
  - 新增「第一步：先看懂 4 个概念」表格——`proxy-providers`（订阅集合）/ `proxy-groups`（策略组）/ `rule-providers`（规则集）/ `rules`（规则），各配一句大白话解释，并补一段四者分工说明。
  - 「第二步：复制最精简配置」重写示例 YAML：修正原草稿注释错误（`type` / `behavior` / `url` 三行注释均误写「规则集名称，可自定义」、`rules:` 块注释误写「规则集名称，可自定」、`interval: 3600` 注释句子截断为「每隔1小时从」）；注释按 CJK 双宽显示宽度统一对齐；订阅集合名由 `cloudflare` 改为 `airport`（原名易与 CDN 混淆）。
  - 修正示例 bug：原 `rules` 引用 `RULE-SET,youtube,...`，但 `rule-providers` 只定义了 `google`，小白照抄必然加载失败；改为引用 `google` 保持自洽。
  - 「第三步：常见问题」5 条：配置粘到哪（按软件分述）/ 没有机场能否用 / 如何追加规则集（附 openai 扩展示例）/ 规则集下载失败排查 / Google 打不开排查。
  - 明确适用软件范围：mihomo / Clash 系（OpenClash、ClashX Meta、Clash Verge、Clash for Android、Stash）；Surge、Shadowrocket 语法不同，引导使用各自软件内置的规则集功能。
- 校验：板块内 2 个 yaml 代码块均 `yaml.safe_load` 通过；另写脚本校验引用一致性——`rules` 引用的 rule-provider / proxy-group、`use` 引用的订阅均已定义。
- Git：main 提交 `c33df9d` → `git push origin main`（`0fabf39..c33df9d`）→ `git rev-list --left-right --count origin/main...HEAD` 输出 `0 0` → 切回 `feature/workbuddy-add-log-domain`。
- 备注：开头一句由「一套长期维护……」补为「clash-proxy是一套长期维护……」，为上一轮遗留的未提交草稿改动，随本提交一并入库。
- **流程修订（当日，用户裁决）**：用户明确「任何改动都走分支，再进 main」，废止「README 等文档类改动可直接提交 main」的做法。规则已同步写入 `AGENTS.md`「Git 工作流」；`fill-domains-from-log` skill 原有「main 全程只读、所有编辑发生在 feature 分支」本就与裁决一致。`c33df9d` 直接提在 main 上属既成事实（禁强推，不回溯历史），**此后一切改动（含文档、脚本）一律先走 feature 分支再 `--no-ff` 合并进 main**。

## 2026-10-16 漏网之鱼归类：digicert.cn 归入 direct.yaml、Apple 推送 IP 归入 apple.yaml（自动化运行）

- 数据来源：
  - `log/clashx-meta-log/2026-10-15_08-42-40`（昨日日志）。`diff -rq` 与仓库副本**完全一致**（该目录本日上午已由人工会话处理过 15:30–次日 00:29 的全部增量）→ **零新增**，逐项复核确认。
  - `log/clashx-meta-log/2026-10-16_08-15-39`（今日日志，上轮 cp 入库备用但未分析）。差集检查发现源目录当日**持续追加至 12:13**（新增 `clashx_core_16_12-10-27/12-13-14/12-13-41.log`）→ 重新 `cp -R` 同步后提取到增量。**本轮的实质产出全部来自该目录。**
- 提取结果：`2026-10-15_08-42-40` → `match Match` 域名 80 个 + 裸 IP 0 个；`oc-cn-domain` 域名 65 个 + 裸 IP 1 个（`120.53.53.53`，已覆盖）。`2026-10-16_08-15-39` → `match Match` 域名 4 个 + 裸 IP 1 个；`oc-cn-domain` 域名 34 个 + 裸 IP 1 个（同上）。
- **补录 2 个目标 / 2 个文件**（无人值守默认策略：仅补「与已覆盖主域同厂商、语义无歧义的兄弟域」）：
  - `direct.yaml`「证书验证（2026-06-25 补录）」分组 +1：`DOMAIN-SUFFIX,digicert.cn`。依据：源 `cacerts.digicert.cn`（`oc-cn-domain` 命中，进程 `trustd`，端口 80 的 CA 证书校验流量），组内已有 `DOMAIN-SUFFIX,cacerts.digicert.com` —— **同品牌标签 `digicert` 在库内已有被覆盖 TLD（`.com`）+ 主机前缀 `cacerts.` 完全一致 + 进程 `trustd` 与分组「证书验证」语义吻合**，三重印证构成零歧义 TLD 变体补录。payload 239 → 240 条。
  - `apple.yaml`「Apple 推送 apsd（2026-09-29 漏网之鱼补录）」分组 +1：`IP-CIDR,17.57.0.147/32,no-resolve`。依据：源 `17.57.0.147:443`（`match Match`，进程 `iCloudNotificationAgent`），与同组既有 `17.57.145.0/24` **同厂商（Apple `17/8` 段）+ 同推送语义 + 同 `17.57.*` 段**，沿用 2026-10 早前「裸 IP 按归属归类并加 `no-resolve`」（先例 `120.53.53.53`）的处理路径。payload 101 → 102 条。
- **待人工确认（未落盘）10 项**：
  - `mdoelscope.ai`（**本轮新增**，源 `mdoelscope.ai:443`，进程 `firefox` 22 次）—— 域名标签与已覆盖的 `modelscope.ai`（`alibaba-global.yaml`）**仅字母转位之差**（`mdoel` ↔ `model`），属疑似错拼 / 仿冒域，**不是同标签 TLD 变体**，不得按兄弟域补录，留待人工裁决。
  - `oceanengine.com`（`athena-api.`，进程 `Lark Helper`，**连续第六轮遗留**）、`logitechg.com`（`updates.optionsplus.logitechg.com`，进程 `logioptionsplus_updater`）、`logitech.io`（上轮遗留）—— 本仓库无对应厂商锚点，建 `logitech.yaml` 属新增厂商文件。
  - `fastly-analytics.com`（`*.u.fastly-analytics.com`，与库内 `fastly.net` 非同品牌）、`surfsharkdns.com`（`*.ipv4.surfsharkdns.com`）、`icanhazip.com`（`ipv4.` / `ipv6.`）—— 独立厂商，无已覆盖锚点。
  - `123169.xyz`（`api.`）、`999831.xyz`（`cf.`）、`111666.best`（`i.`）—— 无品牌标识、无可参照厂商。
- 整批跳过（已被现有规则覆盖，非规则缺失）：bilibili 系（`bilibili.com` / `bilivideo.com` / `bilivideo.cn` / `hdslb.com` / `mcdn.bilivideo.cn` → `bilibili.yaml`）；微信系（`weixinbridge.com` / `qpic.cn` / `qlogo.cn` / `servicewechat.com` → `wechat.yaml`）；WPS 系 5 主域（`wps.cn` / `wpscdn.cn` / `qwps.cn` / `ksosoft.com` / `ksord.com` → `direct.yaml`）；商汤 SenseNova 系 3 主域（`sensecoreapi.cn` / `sensenova.cn` / `sensecore.cn` → `direct-ai.yaml`）；腾讯系（`cloud.tencent.com` / `tencent-cloud.cn` / `gtimg.cn` → `tencent.yaml`）；`mountaintoys.cn` / `myip.ipip.net` / `mirrors.tuna.tsinghua.edu.cn` / `analytics.brew.sh` / `ftpmirror.gnu.org` / `mirror.team-cymru.com` → `direct.yaml` / `proxy.yaml` 已覆盖；`hm.baidu.com` → `baidu.yaml`；裸 IP `120.53.53.53`（`direct.yaml` 中国移动分组）；`monitor_browser`（无 TLD 伪域名，脚本已过滤）。
- 跳过（历史已判定，不重复收录）：`etahub.com` / `static.cloudflareinsights.com`（`reject.yaml` 上游已收录）；`antpeak.com` / `hibchr.com` / `zorvian.com`（2026-10-04 判定无主广告 / 追踪端点）。
- 重复检查结果：`python3 scripts/find_duplicates.py` 扫描 42 个文件 → 跨文件重复 1 项（`DOMAIN-SUFFIX,settings.crashlytics.com`，`direct.yaml` / `google.yaml` 历史基线）、文件内重复 0 项，**本次未引入新增重复**。语法校验：`direct.yaml`（payload 240）、`apple.yaml`（payload 102）均 `yaml.safe_load` 通过。
- Git：feature/workbuddy-add-log-domain 提交 `155bd0b` → `--no-ff` 合并回 main（merge `0fabf39`）→ `git push origin main`（`318bc9d..0fabf39`）→ 同步 `0  0` → 切回 feature。
- 本轮新经验：
  - **增量可能出现在「今日」目录而非「昨日」目录**：本轮昨日（10-15）目录与仓库副本完全一致、零新增，实质产出全部来自今日（10-16）目录 —— 该目录上轮仅「cp 入库备用、未分析」。**差集带出的目录必须真正跑一遍提取，不能因「所属日期不是昨日」就只 cp 不分析。**
  - **`diff -rq` 会出现双向「Only in」**：ClashX Meta 会轮转 / 裁剪 core 日志，源目录可能已删除旧 core 文件而生成新 core 文件（本轮 `2026-10-16_08-15-39` 中 `08-16-20` / `09-37-37` 仅存于仓库副本，`12-10-27` / `12-13-14` / `12-13-41` 仅存于源目录）。同步时用 `cp -R <src>/. <dst>/` 只增不删，可保留全部历史证据；判断「是否有增量」应以**源目录新增文件**为准。
  - **裸 IP 补录的判据是「同厂商 IP 分组已存在」**：`IP-CIDR` 条目不受「同主域」规则约束，改为看进程 + 是否已有同厂商的 IP 段分组（本轮 Apple 推送组已有 `17.57.145.0/24`）。

## 2026-10-16 漏网之鱼归类：10-15 日志增量补录 7 个域名（tencent +3 / proxy +3 / direct +1，人工会话裁决）

- 数据来源：`log/clashx-meta-log/2026-10-15_08-42-40`（昨日日志）。**增量发现**：该目录 10-15 当天运行（changelog 2026-10-15 条目）已处理过 15:30 快照，但源目录当天持续追加至 10-16 00:29，且含 10-15 23:57 重启生成的 `clashx_core_15_23-57-46.log`。本轮 `diff -rq` 发现仓库副本与源目录不一致后重新 `cp -R` 同步并提取，增量中产生新域名；15:30 快照内的主域全部已在当日处理完毕，零新增。另按差集约定将源目录今天生成的 `2026-10-16_08-15-39` 一并入库备用（非本轮目标，未分析）。
- **补录 7 个域名 / 3 个文件**（本轮为人工会话，4 组候选经用户逐项裁决）：
  - `tencent.yaml` +3：`cloud.tencent.com`、`tencent-cloud.cn` 归入「腾讯云」分组（覆盖 act-api./ping./sensors. cloud.tencent.com 与 cloudcache./dscache./qcloudimg. tencent-cloud.cn 共 6 个 oc-cn-domain 域名，进程 firefox）；`gtimg.cn` 归入「腾讯静态资源」分组（源自 `midas.gtimg.cn`，与文件内已有 `gtimg.com` 为同标签多 TLD 变体，锚点明确）。payload 14 → 17。
  - `proxy.yaml` +3：`brew.sh` 追加至 `formulae.brew.sh` 所在「漏网之鱼（2026-06-06）」分组（源自 `analytics.brew.sh`，curl 106 次，Homebrew 遥测端点；用户裁决补主域而非精确子域）；`gnu.org` 归入「Linux 社区」分组（源自 `ftpmirror.gnu.org`，curl 4 次）；`team-cymru.com` 新建「安全研究 / 恶意软件库（2026-10-16 漏网之鱼补录）」分组（源自 `mirror.team-cymru.com`，curl 6 次，Team Cymru 恶意软件哈希库镜像；后两项为用户裁决的海外站点默认归 proxy）。payload 845 → 848。
  - `direct.yaml` +1：`tsinghua.edu.cn` 新建「国内教育网镜像（2026-10-16 漏网之鱼补录）」分组（源自 `mirrors.tuna.tsinghua.edu.cn`，git-remote-http 8 次，清华大学 TUNA 镜像站，用户裁决归 direct）。payload 238 → 239。
- 整批跳过（已被现有规则覆盖，非规则缺失）：bilibili 系（bilibili.com / bilivideo.com / bilivideo.cn / hdslb.com → bilibili.yaml）；微信系（weixinbridge.com / qpic.cn / qlogo.cn / shortcloud.weixin.com / servicewechat.com → wechat.yaml）；WPS 系 5 主域（wps.cn / wpscdn.cn / qwps.cn / ksosoft.com / ksord.com → direct.yaml，进程 wpscloudsvr / wpsoffice）；商汤 SenseNova 系 3 主域（sensecoreapi.cn / sensenova.cn / sensecore.cn → direct-ai.yaml）；mountaintoys.cn → direct.yaml；hm.baidu.com → baidu.yaml；myip.ipip.net → direct.yaml；裸 IP `120.53.53.53`（direct.yaml 中国移动分组）。
- 跳过（历史已判定，不重复添加）：`etahub.com` / `static.cloudflareinsights.com`（reject.yaml 上游已收录）；`antpeak.com` / `hibchr.com` / `zorvian.com`（2026-10-04 判定无主广告/追踪端点）。
- **待人工确认（维持挂起，本轮未再提问）8 项**：`logitechg.com`（Logitech 系，本仓库无覆盖锚点，建 logitech.yaml 属新增厂商文件）、`fastly-analytics.com`（与库内 fastly.net / fastly-edge.com 非同一品牌）、`surfsharkdns.com`（VPN DNS 探针，独立厂商）、`icanhazip.com`（IP 查询，与「IP综合测试」组仅类别相近非同厂商）、`123169.xyz` / `999831.xyz` / `111666.best`（无品牌标识、无可参照厂商）、`oceanengine.com`（巨量引擎广告域，**连续第五轮遗留**，Lark Helper 发起）。
- 重复检查结果：`python3 scripts/find_duplicates.py` → 跨文件重复 1 项（`DOMAIN-SUFFIX,settings.crashlytics.com`，direct.yaml / google.yaml 历史基线）、文件内重复 0 项，本次未引入新增重复。语法校验：tencent.yaml（payload 17）、proxy.yaml（payload 848）、direct.yaml（payload 239）均 `yaml.safe_load` 通过。
- Git：feature/workbuddy-add-log-domain 提交 `45d2fb7` → `--no-ff` 合并回 main（merge `1dd4cac`）→ `git push origin main`（`d9dceb7..1dd4cac`）→ 同步 `0 0` → 切回 feature/workbuddy-add-log-domain。
- 本轮新经验：**当日运行过的日志目录仍可能有增量**。10-15 条目把 `2026-10-15_08-42-40` 作为「今日日志」处理，但 ClashX Meta 日志文件夹当天持续追加（本例跨日至 10-16 00:29，且 23:57 重启新增一个 core 日志文件）。仅凭 changelog 有该目录记录就判「已处理」会漏掉增量；**必须 `diff -rq` 源目录与仓库副本**，不一致时同步后重新提取，再与 changelog 已处理主域集合对比定位增量。

## 2026-10-15 漏网之鱼归类：browserleaks.net / browserleaks.org 归入 proxy.yaml、servicewechat.com 归入 wechat.yaml（自动化运行）

- 数据来源：`log/clashx-meta-log/2026-10-14_08-44-29`（昨日）、`log/clashx-meta-log/2026-10-15_08-42-40`（今日）。差集检查发现源目录 `~/.config/clash.meta/logs/` 有、仓库 `log/` 无的目录共上述 2 个，均已 `cp -R` 只增不删入库，入库后复核无差异。
- 提取结果：
  - `2026-10-14_08-44-29`：`match Match` 域名 2 个（`etahub.com`、`updates.optionsplus.logitechg.com`）、裸 IP 0 个；`oc-cn-domain` 域名约 95 个（bilibili 系 CDN 节点 `cn-*-ct-*` / `upos-sz-*` / `mcdn.bilivideo.cn`、`*.edge.mountaintoys.cn`、微信系 `weixinbridge` / `qpic.cn` / `qlogo.cn` / `shortcloud.weixin.com` 为主）、裸 IP 1 个（`120.53.53.53`，已覆盖）。
  - `2026-10-15_08-42-40`：`match Match` 域名 30 余个（以 `browserleaks` DNS 泄漏探针随机子域、`*u.fastly-analytics.com`、`surfsharkdns.com`、`icanhazip.com` 为主）、裸 IP 0 个；`oc-cn-domain` 域名约 43 个（bilibili 系、微信系、`myip.ipip.net`、`athena-api.oceanengine.com`、`res.servicewechat.com`）、裸 IP 1 个（`120.53.53.53`）。
- **补录 3 个域名 / 2 个文件**：
  - `proxy.yaml`「IP综合测试」分组 +2：`DOMAIN-SUFFIX,browserleaks.net`、`DOMAIN-SUFFIX,browserleaks.org`。依据：该组已覆盖同品牌 `.com`（`browserleaks.com`），`.net` / `.org` 与 `.com` 为同一产品（浏览器指纹 / IP 测试站）的同标签多 TLD 变体，属零歧义兄弟域补录，沿用 2026-10-09 `xvideos.com`→`xvideos.net` 的判定路径。payload 843 → 845 条。
  - `wechat.yaml` 新增「微信小程序服务（2026-10-15 漏网之鱼补录）」分组 +1：`DOMAIN-SUFFIX,servicewechat.com`。依据：源 `res.servicewechat.com`（oc-cn-domain 命中，进程 `WeChatAppEx Helper`），品牌标识 `wechat` 字面在域名内，仓库已有微信厂商文件 `wechat.yaml`（覆盖 `weixin.com` / `weixinbridge.com` / `qpic.cn` / `qlogo.cn`）—— 满足「同厂商 + 语义无歧义」。payload 5 → 6 条。
- **待人工确认（未落盘，均无「已覆盖主域」可作同厂商参照，需外部知识定厂商）**：
  - `logitechg.com`（`updates.optionsplus.logitechg.com`，进程 `logioptionsplus_updater`）、`logitech.io`（上轮遗留）—— Logitech 系，但本仓库无任何已覆盖的 Logitech 主域，建 `logitech.yaml` 属新增厂商文件，留待人工裁决。
  - `fastly-analytics.com`（`*.u.fastly-analytics.com`）—— 与库内 `fastly.net` / `fastly-edge.com` 非同品牌（`analytics` 后缀语义不同），不构成兄弟域。
  - `surfsharkdns.com`（`*.ipv4.surfsharkdns.com`，Surfshark VPN DNS 探针）、`icanhazip.com`（`ipv4.` / `ipv6.`）—— 均为独立厂商，无已覆盖锚点（与「IP综合测试」分组的 `ipify.org` / `ipinfo.io` 仅类别相近、非同厂商）。
  - `123169.xyz`（`api.`）、`999831.xyz`（`cf.`）、`111666.best`（`i.`，上轮遗留）—— 无品牌标识、无可参照厂商。
  - `oceanengine.com`（`athena-api.`，进程 `Lark Helper`，**连续第四轮遗留**）—— 巨量引擎广告域，本仓库无覆盖锚点。
  - `browserleaks` 已解决，移出待确认清单。
- 整批跳过（已被现有规则覆盖，非规则缺失）：bilibili 系（`bilibili.com` / `bilivideo.com` / `bilivideo.cn` / `biliimg.com` / `hdslb.com` → bilibili.yaml）；微信系（`weixin.com` / `weixinbridge.com` / `qpic.cn` / `qlogo.cn` → wechat.yaml）；`ipip.net` → direct.yaml「域名查询」分组；`mountaintoys.cn` → direct.yaml；裸 IP `120.53.53.53`（direct.yaml 中国移动分组）。
- 跳过（历史已判定，不重复添加）：`etahub.com` / `static.cloudflareinsights.com`（reject.yaml 上游已收录）；`antpeak.com` / `hibchr.com` / `zorvian.com`（2026-10-04 判定无主广告/追踪端点）；`monitor_browser`（无 TLD 伪域名，脚本已过滤）。
- 重复检查结果：`python3 scripts/find_duplicates.py` → 跨文件重复 1 项（`DOMAIN-SUFFIX,settings.crashlytics.com`，direct.yaml / google.yaml 历史基线）、文件内重复 0 项，**本次未引入新增重复**。语法校验：`proxy.yaml`（payload 845）、`wechat.yaml`（payload 6）均 `yaml.safe_load` 通过。
- Git：feature `2cd9aeb` → `--no-ff` 合并回 main（merge `d9dceb7`）→ `git push origin main`（`9b1ea21..d9dceb7`）→ 同步 `0  0` → 切回 feature/workbuddy-add-log-domain。
- 本轮新增判定经验：**按「品牌标签」而非「全域名」grep 全库**。前几轮只 grep `browserleaks.net` 得 NONE 即列为待确认，遗漏了 `.com` 锚点；改为按标签 `browserleaks` grep 后才发现 `proxy.yaml` 已有 `browserleaks.com`，`.net` / `.org` 遂成零歧义兄弟域。**TLD 变体（同标签 `.com`/`.net`/`.org`）在库内有任一被覆盖时，其余 TLD 属可补录范围。**

## 2026-10-13 漏网之鱼归类：time1.cloud.tencent.com 归入 tencent.yaml、bytescm.com / bytetcc.com 归入 bytedance.yaml（自动化运行）

- 数据来源：`log/clashx-meta-log/2026-10-13_09-14-45`、`log/clashx-meta-log/2026-10-13_11-06-26`（差集检查发现源目录 `~/.config/clash.meta/logs/` 有、仓库 `log/` 无，已 `cp -R` 入库）。另复核昨日日志 `2026-10-12_09-38-05`：与仓库副本 `diff -rq` 完全一致（源目录内容自上次 cp 后未再增长），该轮已处理，本次零新增。
- 提取结果：
  - `2026-10-13_09-14-45`：`match Match` 域名 21 个、裸 IP 0 个；`oc-cn-domain` 域名 57 个（以 bilibili 系 CDN 节点（`cn-*-ct-*` / `upos-sz-*` / `mcdn.bilivideo.cn` 实例名）、baidu 静态资源、广东政务站、`*.edge.mountaintoys.cn` 为主）、裸 IP 1 个（`120.53.53.53`，已覆盖）。
  - `2026-10-13_11-06-26`：`match Match` 域名 0 个；`oc-cn-domain` 域名 5 个（`badjs.` / `cube.weixinbridge.com`、`mmbiz.` / `mmecoa.qpic.cn`、`wx.qlogo.cn`，进程 `WeChatAppEx Helper` / `WeChat`）、裸 IP 1 个（`120.53.53.53`）。
- 补录 3 个域名 / 2 个文件：
  - `tencent.yaml`「腾讯子域补充」分组 +1：`DOMAIN-SUFFIX,time1.cloud.tencent.com`。依据：`time1.cloud.tencent.com`（oc-cn-domain 命中，进程 `Lark Helper`），属 `*.tencent.com` 精确子域 —— 按既定约定为归属零歧义安全区，与同组 `copilot.tencent.com` / `lightai.cloud.tencent.com` 同类。payload 13 → 14 条。
  - `bytedance.yaml` 新增「字节系 CDN / 配置（2026-10-13 漏网之鱼补录）」分组 +2：`DOMAIN-SUFFIX,bytescm.com`、`DOMAIN-SUFFIX,bytetcc.com`。依据：源日志 `lf-cdn-tos.bytescm.com`、`lf3-config.bytetcc.com`（均 oc-cn-domain 命中，发起进程 `Feishu`，字节系产品），且两域均为 `byte*` 前缀，与文件内既有的 `byteimg.com` / `bytetos.com` / `byteacctimg.com` / `bytedanceapi.com` 同族约定一致 —— 沿用 2026-10-12 `bdimg.com`（凭 `bdstatic.com` 同族先例补入）的判定路径。payload 19 → 21 条。
- 整批跳过（已被现有规则覆盖，非规则缺失）：bilibili 系（`bilibili.com` / `biliapi.com` / `bilivideo.com` / `bilivideo.cn` / `hdslb.com` → bilibili.yaml）；微信系（`weixinbridge.com` / `qpic.cn` / `qlogo.cn` → wechat.yaml）；`baidu.com` → baidu.yaml；`mountaintoys.cn` → direct.yaml；裸 IP `120.53.53.53`（direct.yaml 中国移动分组）；`monitor_browser` / `wpad`（无 TLD 伪域名，脚本已过滤）。
- 跳过（历史已判定，不重复添加、不提问）：`akstat.io`（`17de4c1f.akstat.io`）、`go-mpulse.net`（`c.` / `s.` 子域）—— 二者均已在本文件早前条目的「跳过项（现已被 reject.yaml 覆盖）」清单中登记，直接跳过。
- 待人工确认 12 项（未落盘，均无「已覆盖主域」可作同厂商参照，需外部知识定厂商）：`asus.com` 系（12 个主机名：`asus-brand-assistant.` / `asuschatapi.` / `demeter.` / `dlcdnimgs.` / `dlcdnwebimgs.` / `km-ap.` / `kmpic.` / `mwservice.` / `nomos.` / `odinapi.` / `router.` / `www.`，华硕主域在本仓库无任何覆盖，建 `asus.yaml` 属新增厂商文件，留待人工裁决）、`bazaarvoice.com`（`apps.` / `network-a.`，评论 SaaS）、`fonts.net`（`cdn.fonts.net`）、`logitech.io`（`datapipeline.` / `flow.`，进程 `logioptionsplus_agent`）、`codegang.top`（`mc.`，firefox 80 次）、`romleyuan.com`（`www.`，firefox 156 次）、`oceanengine.com`（`athena-api.`，Lark Helper，**连续第三轮遗留**）、`gd.gov.cn`（`app.` / `statistics.` / `tyrz.`）、`gdzwfw.gov.cn`（`static.` / `www.` / `xtbg.`）、`sz.gov.cn`（`zjj.`，上述三项国内政务站，上轮已列待确认）、`ntp.org.cn`（`cn.` / `edu.`，Lark Helper，运营方需外部知识确认）、`yhgfb-cn-static.com`（`lf-rc1.`，Feishu，域名内无字节/飞书品牌标识，命名约定也不匹配 `byte*` 族）。
- 重复检查：`python3 scripts/find_duplicates.py` 扫描 42 个文件，跨文件重复 1 项、文件内 0 项 —— 仅 `DOMAIN-SUFFIX,settings.crashlytics.com`（direct.yaml / google.yaml）历史基线，本次新引入 0 项。语法校验：tencent.yaml（payload 14 条）、bytedance.yaml（payload 21 条）均通过 `yaml.safe_load`。
- Git：feature/workbuddy-add-log-domain 提交 `98efe77` → main `--no-ff` 合并 `dec0f07` → `git push origin main`（`11291cb..dec0f07`）→ 同步状态 `0  0` → 切回 feature。
- **环境变更（与上轮相反）**：本机代理 `http://127.0.0.1:7893` 本次**恢复可用**（`nc -z` 探测成功），GitHub 直连反而不通（`curl --noproxy` 返回 000），故 git 操作沿用默认配置走代理即成功，无需 `-c http.proxy=` 禁用。结论：每轮开始前先探测 7893 与 GitHub 直连可用性，按结果择路。

## 2026-10-12 漏网之鱼归类：bdimg.com 归入 baidu.yaml、sentry-cdn.com 归入 microsoft.yaml（自动化运行）

- 数据来源：`log/clashx-meta-log/2026-10-12_09-38-05`（今日日志；差集检查发现源目录 `~/.config/clash.meta/logs/` 有、仓库 `log/` 无，已 `cp -R` 入库）。另复核昨日日志 `2026-10-11_08-33-37`（该轮 2026-10-11 已处理过，本次再次核验）。
- 提取结果：
  - 2026-10-12：`match Match` 域名 24 个、裸 IP 0 个；`oc-cn-domain` 域名约 60 个（以 bilibili 系 CDN 节点、zhihu 图片 CDN、baidu 静态资源、`*.edge.mountaintoys.cn` 为主，主域高度集中）、裸 IP 1 个（`120.53.53.53`，已覆盖）。
  - 2026-10-11：`match Match` 域名 12 个、裸 IP 0 个；`oc-cn-domain` 域名 3 个 + 裸 IP 1 个。**逐项复核全部已覆盖或属历史判定项，零新增**（`feishucdn.com` 已入库、`lightai.cloud.tencent.com` 已覆盖、7 个 `*.paypal.com` 由 us-payment.yaml 覆盖、`rdap.org` / `rdap.verisign.com` 由 direct.yaml RDAP 分组覆盖）。
- 补录 2 个域名 / 2 个文件：
  - `baidu.yaml` +1：`DOMAIN-SUFFIX,bdimg.com`。依据：`apps.bdimg.com`（oc-cn-domain 命中），与文件内已覆盖 `baidu.com` / `bdstatic.com` 同系，沿用 2026-10-07 `bdstatic.com` 的「百度静态资源 CDN」补录先例。payload 2 → 3 条。
  - `microsoft.yaml`「第三方依赖服务」分组 +1：`DOMAIN-SUFFIX,sentry-cdn.com`。依据：`browser.sentry-cdn.com`（Sentry 浏览器 SDK CDN），与同组既有 `DOMAIN-SUFFIX,sentry.io` 同厂商；该组已有 `intercom.io` + `intercomcdn.com` 的「厂商 + 其 CDN」成组约定，语义零歧义。payload 70 → 71 条。
- 整批跳过（已被现有规则覆盖，非规则缺失）：bilibili 系（`bilibili.com` / `biliimg.com` / `hdslb.com` / `bilivideo.com` / `bilivideo.cn` / `biligame.com` → bilibili.yaml）；`zhihu.com` / `zhimg.com` → direct.yaml；`baidu.com` / `bdstatic.com` → baidu.yaml；`mountaintoys.cn` → direct.yaml；裸 IP `120.53.53.53`（direct.yaml 中国移动分组）；`monitor_browser`（无 TLD 伪域名）。
- 跳过（历史已判定，不重复添加）：`static.cloudflareinsights.com`（reject.yaml 上游已收录）；`antpeak.com` / `hibchr.com` / `zorvian.com`（2026-10-04 判定无主广告/追踪端点）。
- 待人工确认 19 项（未落盘，均无「已覆盖主域」可作同厂商参照，需外部知识定厂商）：`yipee.cc`（`3c.yipee.cc`）、`webpushr.com`（`analytics.` / `bot.` / `cdn.` 推送服务）、`cyntelli.com`（`caesar-api.` / `cpt.`）、`canvasjs.com`（图表库）、`firstpromoter.com`（联盟 SaaS）、`jquery.com`（`code.jquery.com` CDN）、`yadro.ru`（`counter.yadro.ru` 俄系统计埋点，疑广告追踪）、`reincubate.com`（`di-api.`）、`adgeek.net`（`echo.` / `r.` 广告）、`imei.org`、`imei.info`、`iunlocker.com`、`gtranslate.net`（`tdns3.`）、`fontawesome.com`（`use.` CDN）、`wrappixel.com`、`apeaksoft.com`、`i4.cn`（`d-image.` / `url.` / `www.`，疑爱思助手）、`volceapplog.com`（`mcs.volceapplog.com`，疑火山引擎应用日志，但发起进程为 firefox，无字节系进程证据），以及上轮遗留 `oceanengine.com`（`athena-api.`）。
- 重复检查：`python3 scripts/find_duplicates.py` 扫描 42 个文件，跨文件重复 1 项、文件内 0 项 —— 仅 `DOMAIN-SUFFIX,settings.crashlytics.com`（direct.yaml / google.yaml）历史基线，本次新引入 0 项（脚本退出码 1 系该历史项所致）。语法校验：baidu.yaml（payload 3 条）、microsoft.yaml（payload 71 条）均通过 `yaml.safe_load`。
- Git：feature/workbuddy-add-log-domain 提交 `ab077f0` → main `--no-ff` 合并 `11291cb` → `git push origin main`（`c444b06..11291cb`）→ 同步状态 `0  0` → 切回 feature。
- **环境变更（重要）**：本机 git 配置的代理 `http://127.0.0.1:7893` 本次不可用（无监听进程），`git fetch` 直接报 `Failed to connect to 127.0.0.1 port 7893`；实测 GitHub 直连可达（curl 200），故本次全部 git 操作改用 `git -c http.proxy= -c https.proxy=` 临时禁用代理执行，fetch/pull/push 均成功。RDAP 等外网查询若仍需代理，须先确认 7893 是否恢复。

## 2026-10-11 漏网之鱼归类：bytedanceapi.com 归入 bytedance.yaml（自动化运行，昨日日志零新增）

- 数据来源（主目标）：`log/clashx-meta-log/2026-10-10_10-25-01`（昨日日志，已由本日上午的运行复制入库）。提取未被本仓库规则覆盖的目标去重后：`match Match` 域名 9 个、裸 IP 0 个；`oc-cn-domain` 域名 86 个（以 `*.edge.mountaintoys.cn` CDN 节点名与 `*.mcdn.bilivideo.cn` 缩略图实例名为主，主域高度集中）、裸 IP 1 个（`120.53.53.53`）。
- **昨日日志零新增**：9 个 match Match 域名逐项核验全部已覆盖或属历史已判定项 —— `contrib.rocks`（github.yaml）、`deepwiki.com` / `railway.com` / `zeabur.com` / `www.onorca.dev` / `dl.macked.site`（proxy.yaml，均为 2026-10-11 人工裁决落盘）、`cdn.ripperhe.com`（direct.yaml 精确 `DOMAIN,` 规则）、`etahub.com` / `static.cloudflareinsights.com`（reject.yaml 上游已收录，历史跳过）。oc-cn-domain 侧 `weixin.com`（wechat.yaml）、`hellogithub.com` / `zvo.cn` / `bobtranslate.com` / `gitcode.com`（direct.yaml）、`copilot.tencent.com` / `lightai.cloud.tencent.com`（tencent.yaml）均已覆盖；裸 IP `120.53.53.53` 由 direct.yaml:274 `IP-CIDR,120.53.53.53/32,no-resolve` 覆盖。
- **差集检查（本次新增发现）**：源目录 `~/.config/clash.meta/logs/` 有、仓库 `log/clashx-meta-log/` 无的历史日志目录共 5 个 —— `2026-10-01_09-40-31`、`2026-10-01_10-09-27`、`2026-10-01_10-32-57`、`2026-10-03_08-54-53`、`2026-10-04_10-20-36`，已一并 `cp -R` 入库（差集复核输出为空）并提取补处理。经 changelog 比对，10-01 / 10-04 对应日期此前已有处理记录（2026-09-30 / 10-01 / 10-04 条目：`zoro.build`→direct.yaml、`nube.sh` / `pynesys.io` / `pynecore.org`→proxy.yaml、`longbridge.cn`→hk-broker.yaml、`investsmatters.com` 判 NXDOMAIN 不归类），缺的只是仓库 `log/` 副本，属复制约定缺口而非漏跑；`2026-10-03` 目录无对应 changelog 条目。
- 补录 1 个域名 / 1 个文件：`bytedance.yaml` 新增「字节系 API（2026-10-11 漏网之鱼补录）」分组 +1 —— `DOMAIN-SUFFIX,bytedanceapi.com`。依据：源自 `2026-10-03` 日志的 `imagex.bytedanceapi.com`（`Trae CN Helper` 发起 8 次，oc-cn-domain 命中），与文件内已覆盖 `bytedance.com` 同厂商、品牌直接体现在域名内，且进程为字节系 Trae，属「同厂商无歧义兄弟域」，payload 18 → 19 条。
- 待人工确认 19 项（未落盘，均无「已覆盖主域」可作同厂商参照，需外部知识定厂商）：`hisball.com`（Chrome Helper，无产品指向）、`qiyukf.com` + `127.net`（firefox，疑网易七鱼 / 网易 NOS）、`centralnic.com`（`rdap.centralnic.com`，curl 发起，RDAP 端点，建议归 direct.yaml「域名查询 / RDAP」分组）、`gdzwfw.gov.cn` / `gd.gov.cn` / `sz.gov.cn`（firefox，国内政务站）、`browserleaks.net`、`fastly-analytics.com`、`surfsharkdns.com`、`icanhazip.com`、`sibforms.com`、`trendshift.io`、`iconscout.com`、`nocobase.com`、`schemastore.org`、`111666.best`、`123169.xyz`，以及上轮遗留的 `oceanengine.com`（`athena-api.oceanengine.com`）。
- 跳过（历史已判定，不重复添加）：`antpeak.com` / `hibchr.com` / `zorvian.com`（2026-10-04 判定无主广告/追踪端点）；`etahub.com` / `cloudflareinsights.com` / `clarity.ms`（reject.yaml 上游收录）；`investsmatters.com`（2026-09-30 判 NXDOMAIN 域名失效，不归类）。
- 重复检查：`python3 scripts/find_duplicates.py` 扫描 42 个文件，跨文件重复 1 项、文件内 0 项 —— 仅 `DOMAIN-SUFFIX,settings.crashlytics.com`（direct.yaml / google.yaml）历史基线，本次新引入 0 项。语法校验：bytedance.yaml（payload 19 条）通过 `yaml.safe_load`。
- Git：feature/workbuddy-add-log-domain 提交 `b6e4c20` → main `--no-ff` 合并 `11a2315` → `git push origin main`（`6d4ec95..11a2315`）→ 同步状态 `0  0` → 切回 feature。
- 勘误：本次提交信息中「其余 13 个未覆盖候选域名」为笔误，实际待人工确认 19 项（以本节清单为准）。教训：提交前先算准计数再写入提交信息。

## 2026-10-11 漏网之鱼归类：feishucdn.com 归入 bytedance.yaml（skill v2.1.0 feature 分支循环首次实跑）

- 数据来源：`log/clashx-meta-log/2026-10-11_08-33-37`（差集检查发现源目录有、仓库 `log/` 无；10-10 与 10-09 已在今日两次运行中处理完毕）。提取未被本仓库规则覆盖的目标去重后：`match Match` 域名 12 个、裸 IP 0 个；`oc-cn-domain` 域名 3 个、裸 IP 1 个（`120.53.53.53`，已覆盖）。
- **本次为 skill v2.1.0 新流程（feature 分支循环）的首次实跑验证**，按自动化默认策略执行 review 环节（不调用 AskUserQuestion）。
- 补录 1 个域名 / 1 个文件：`bytedance.yaml`「Feishu / 飞书」分组 +1 —— `DOMAIN-SUFFIX,feishucdn.com`。依据：源自 `lf-imfile-cn.feishucdn.com`（`Lark Helper` 发起，oc-cn-domain 命中），`feishucdn.com` 是已收录 `feishu.cn` 的同厂商 CDN 兄弟域，语义零歧义，payload 17 → 18 条。
- 整批跳过（已被现有规则覆盖，非规则缺失）：`www.` / `c.` / `c6.` / `t.` / `b.stats.` / `slc.stats.` / `ddbm2.` 共 7 个 paypal.com 子域（`us-payment.yaml` 已有 `DOMAIN-SUFFIX,paypal.com`）；`rdap.org` / `rdap.verisign.com`（direct.yaml 域名查询 / RDAP 分组）；`lightai.cloud.tencent.com`（`tencent.yaml:22` 今日已收录，oc-cn-domain 命中系规则集评估优先级）；裸 IP `120.53.53.53`（direct.yaml 中国移动分组）。
- 跳过（历史已判定，不重复添加）：`antpeak.com`、`hibchr.com`、`zorvian.com`（2026-10-04 判定为无主广告/追踪端点）；`monitor_browser`（无 TLD 伪域名，提取脚本已过滤）。
- 待人工确认 1 项（未落盘）：`athena-api.oceanengine.com` —— 发起进程 `Lark Helper`，但 `oceanengine.com` 主域在本仓库无任何业务规则覆盖（仅 reject.yaml 上游有 `ad.` / `analytics.` 子域），判定厂商需外部知识，且属广告域，不满足「同厂商无歧义兄弟域」补录条件。
- 重复检查：`python3 scripts/find_duplicates.py` 扫描 42 个文件，跨文件重复 1 项、文件内 0 项 —— 仅 `DOMAIN-SUFFIX,settings.crashlytics.com`（direct.yaml / google.yaml），为编辑前历史基线，本次新引入 0 项。语法校验：bytedance.yaml（payload 18 条）通过 `yaml.safe_load`。
- Git（v2.1.0 feature 分支循环首次实跑）：第 0 步 fetch → main pull --rebase（`0 0`）→ feature rebase main → feature 提交 `57cae78` → main `--no-ff` 合并 `6d4ec95` → `git push origin main`（`aa2cf28..6d4ec95`）→ 同步状态 `0  0` → 切回 feature。
- **踩坑（已回补进 SKILL.md 第 14 节）**：`git merge --no-ff` 在无交互终端下会打开编辑器等待输入，进程被 SIGTERM 终止（退出码 137），留下 `.git/MERGE_HEAD` 残留。合并内容本身无冲突，改用 `git commit -m` 补完即可。skill 中已改用 `git merge --no-ff --no-edit` 或 `git merge --no-ff -m "<信息>"`。

## 2026-10-11 PayPal 域名归并至 us-payment.yaml，删除空的 paypal.yaml

- 起因：用户要求把 `paypal.com` / `paypalobjects.com` 添加到 `paypal.yaml`。查证发现两者**均已被收录** —— `paypal.com` 在 `us-payment.yaml:4`（同组另有 10 条精确子域`c.` / `d.` / `t.` / `pics.` / `hcaptcha.` 等），`paypalobjects.com` 在 `direct.yaml:116`（混在按字母序排的杂项站点区）。直接追加到 `paypal.yaml` 会立即触发 `find_duplicates.py` 门禁（跨文件重复由2 项升至 4 项），故先向用户确认处理方式。
- 用户裁决：**归并到 us-payment.yaml**，不保留独立的 paypal.yaml。
- 具体变更：
  - `us-payment.yaml`「PayPal」分组 +1：`DOMAIN-SUFFIX,paypalobjects.com`。
  - `direct.yaml` -1：移除杂项区的 `DOMAIN-SUFFIX,paypalobjects.com`（payload 239 → 238 条）。
  - 删除 `paypal.yaml`（`git rm`）—— 该文件仅有无效占位行 `DOMAIN-SUFFIX,`，与 `steam.yaml` 共享同一条空占位，是跨文件重复历史基线之一。删除后 README「规则文件」表同步移除该行。
  - `scripts/DUPLICATES.md`（入库生成物）随重复检查结果更新。
- 重复检查：**跨文件重复由 2 项降至 1 项** —— `DOMAIN-SUFFIX,` 空占位（paypal/steam）随文件删除消失，仅余 `DOMAIN-SUFFIX,settings.crashlytics.com`（direct.yaml / google.yaml）。文件内重复 0 项。扫描文件数 43 → 42。
- 语法校验：direct.yaml（payload 238 条）、us-payment.yaml（16 条）均通过 `yaml.safe_load`。
- 提交前远程已同步（`0	0`）。提交：aa2cf28，已推送 origin/main（推送后 `0	0`）。

## 2026-10-11 漏网之鱼归类：11 项待确认域名按人工裁决落盘（direct +4 / proxy +6 / github +1）

- 数据来源：`log/clashx-meta-log/2026-10-10_10-25-01`（复制自 `~/.config/clash.meta/logs`）。提取未被本仓库规则覆盖的目标去重后：`match Match` 域名 9 个、裸 IP 0 个；`oc-cn-domain` 域名约 80 个（以 `*.edge.mountaintoys.cn` CDN 节点名与 `*.mcdn.bilivideo.cn` 缩略图实例名为主，主域高度集中）、裸 IP 1 个（`120.53.53.53`）。归并主域后 22 个待判主域。
- **本次为人工会话运行，完整执行 skill v2.0.0 的 `AskUserQuestion` 确认环节**，对 4 组候选归属由用户逐项裁决；其中用户对三个国内域名的「疑似国内」判断要求先查注册信息确认，故补走RDAP + DoH 流程。
- **补录 11 个域名、3 个文件**：
  - `direct.yaml`「其他国内站点（2026-10-11 漏网之鱼补录）」+4：`hellogithub.com` / `zvo.cn` / `bobtranslate.com` / `gitcode.com`。前三项经 RDAP + DoH 确认为国内站点 —— `hellogithub.com` NS 为 `DNS29/30.HICHINA.COM`（阿里云万网，2017 注册）；`bobtranslate.com` NS 为 `VIP1/2.ALIDNS.COM`（阿里云，2022 注册，与已有 `cdn.ripperhe.com` 同作者）；`zvo.cn` A 记录落 `123.60.240.82/83`（阿里云杭州）、`api.translate.zvo.cn` 落 `209.209.9.89`。三项注册商字段均为空数组（隐私保护），但NS/A 记录已足以判定归属。`gitcode.com`（A 记录 `116.205.6.180`，国内 IP）由用户直接裁决归direct。
  - `proxy.yaml` 新增 4 个分组 +6：`railway.com` / `zeabur.com`（海外 PaaS，A 记录分别为 `69.46.46.46` / `38.32.110.58`，境外）；`deepwiki.com`（Cognition AI 代码文档站）/ `onorca.dev`（`Orca Helper` 23 次，桌面端 AI 编程工具）；`macked.site`（用户判定为 Mac 资源站，`dl.macked.site` 落 Cloudflare）；`turingfraud.net`（疑似风控/反欺诈，落 `43.163.16.160`）。
  - `github.yaml`「GitHub 相关工具（2026-10-11 漏网之鱼补录）」+1：`contrib.rocks` —— GitHub README 贡献者头像服务，用户裁决归 github.yaml 保持语义内聚。
- 用户裁决不归类：`vsassets.io`（`anthropic.gallery.vsassets.io` / `anthropic.gallerycdn.vsassets.io`，来自 2026-10-09 日志）。
- 已覆盖整批跳过（命中外部 oc-cn-domain 规则集属规则集评估优先级，非规则缺失）：bilibili 系（bilibili.com / biliimg.com / hdslb.com / bilivideo.com / bilivideo.cn / biligame.com → bilibili.yaml）、微信系（weixinbridge.com / qpic.cn / qlogo.cn / weixin.com → wechat.yaml）、mountaintoys.cn → direct.yaml；裸 IP `120.53.53.53` 已由 direct.yaml 中国移动分组 `IP-CIDR,120.53.53.53/32` 覆盖。
- 跳过（历史已判定，不重复添加）：`etahub.com` —— changelog 2026-09-30 已记录其由 reject.yaml 上游收录；`cloudflareinsights.com` —— 同为 reject.yaml 上游已收录（Cloudflare Web Analytics 埋点）；`cdn.ripperhe.com` —— direct.yaml:209 已有精确规则 `DOMAIN,cdn.ripperhe.com`。
- 未归类（沿用历史裁决）：`antpeak.com`、`hibchr.com`、`zorvian.com`（2026-10-04 已判定为无主广告/追踪端点，本次日志未再现）。
- 重复检查：`python3 scripts/find_duplicates.py` 报跨文件重复 2 项、文件内0 项，均为编辑前历史遗留（`DOMAIN-SUFFIX,` 空占位存在于 paypal.yaml / steam.yaml；`DOMAIN-SUFFIX,settings.crashlytics.com` 存在于 direct.yaml / google.yaml），本次新引入 0 项。语法校验：direct.yaml（payload 239 条）、proxy.yaml（843 条）、github.yaml（10 条）均通过 `yaml.safe_load`。
- 提交前远程已同步（`git rev-list --left-right --count origin/main...HEAD` 输出 `0	0`），工作区仅本次三文件改动。
- 提交：f721767，已推送 origin/main（推送后同步状态 `0	0`）。

## 2026-10-11 漏网之鱼归类：copilot.tencent.com / lightai.cloud.tencent.com 归入 tencent.yaml（自动化运行）

- 数据来源：`log/clashx-meta-log/2026-10-10_10-25-01`（昨日日志，主目标）。另发现 `2026-10-09_09-45-38` 从未被处理（changelog 顶部此前为 2026-10-08 条目、仓库 `log/` 下亦无该目录），本次一并补处理以闭合覆盖缺口。
- **提取结果（2026-10-10）**：`match Match` 域名 9 个、裸 IP 0 个；`oc-cn-domain` 域名约 80 个（仍以 `*.edge.mountaintoys.cn` CDN 节点名与 `*.mcdn.bilivideo.cn` 图片缩略图实例名为主，主域高度集中）、裸 IP 1 个（`120.53.53.53`）。归并主域后 22 个待判主域。
- **提取结果（2026-10-09）**：`match Match` 域名 2 个、裸 IP 0 个；`oc-cn-domain` 域名约 33 个（bilibili 系 + 微信系 + 腾讯子域）、裸 IP 1 个（`120.53.53.53`）。归并主域后全部为已覆盖主域，仅 1 个新主域。
- **本次为无人值守定时自动化运行，无法执行 skill v2.0.0 强制的 `AskUserQuestion` 确认环节。** 沿用 2026-10-07 起约定默认策略：仅补录「与已覆盖主域同厂商、语义无歧义的兄弟域」；其余存疑项一律不落盘，留待人工确认（见下方清单）。
- 补录 1 个分组 2 条（`tencent.yaml` 新增「腾讯子域补充（2026-10-11 漏网之鱼补录）」）：
  - `DOMAIN-SUFFIX,copilot.tencent.com` —— 源自 `copilot.tencent.com`（`CodeBuddy CN Helper` 1 次 + `Electron` 1 次，oc-cn-domain 命中）。为 `*.tencent.com` 精确子域，与文件内已有 `ardot.tencent.com` / `galileotelemetry.tencent.com` 同主域、同 CodeBuddy 语义，无歧义。主域 `tencent.com` 按既定约定不做整体兜底（会与 hk-bank.yaml 的 `tpns.hk.tencent.com` 分组语义冲突），故仍用精确子域写法。
  - `DOMAIN-SUFFIX,lightai.cloud.tencent.com` —— 源自 `lightai.cloud.tencent.com`（`Electron` 1 次，oc-cn-domain 命中）。`*.cloud.tencent.com` 为腾讯云自有域名空间，归属腾讯无歧义，随同批补入。
- 已覆盖整批跳过（命中外部 oc-cn-domain 规则集属规则集评估优先级，非规则缺失）：bilibili 系（bilibili.com / biliimg.com / hdslb.com / bilivideo.com / bilivideo.cn / biligame.com → bilibili.yaml）、微信系（weixinbridge.com / qpic.cn / qlogo.cn / weixin.com → wechat.yaml）、mountaintoys.cn → direct.yaml；裸 IP `120.53.53.53` 已由 direct.yaml 中国移动分组 `IP-CIDR,120.53.53.53/32` 覆盖。
- 跳过（历史已判定，不重复添加）：
  - `etahub.com`（firefox 10 次）—— 2026-10-08 / 更早 changelog 已记录由 reject.yaml 上游收录。
  - `cloudflareinsights.com`（`static.cloudflareinsights.com`，firefox 2 次）—— changelog「跳过项」段已记录由 reject.yaml 上游收录（Cloudflare Web Analytics 埋点）。
  - `cdn.ripperhe.com`（firefox 24 次）—— direct.yaml 第 209 行已有精确规则 `DOMAIN,cdn.ripperhe.com`（Bob 翻译作者 CDN），已覆盖。
- 待人工确认（本次不落盘，粗判依据如下；无「已覆盖主域」可作同厂商参照，故一律不自行拍板）：
  - `contrib.rocks`（com.apple.WebKit.Networking 1 次）—— GitHub README 贡献者头像服务。
  - `deepwiki.com`（com.apple.WebKit.Networking 1 次）—— Cognition 的 AI 代码文档站，疑需代理。
  - `macked.site`（`dl.macked.site`，firefox 2 次）—— 疑 macOS 软件下载站（macked），疑可直连；主域 `macked.com` 未被本仓库覆盖。
  - `railway.com`（com.apple.WebKit.Networking 1 次）—— 海外 PaaS，疑需代理。
  - `zeabur.com`（com.apple.WebKit.Networking 1 次）—— 海外 PaaS（中国台湾团队），疑需代理。
  - `www.onorca.dev`（`Orca Helper` 23 次）—— 桌面端 AI 编程工具，厂商归属无法本地确认。
  - `abroad.hellogithub.com`（com.apple.WebKit.Networking 1 次）—— 国内开源项目推荐站 HelloGitHub，疑可直连。
  - `api.translate.zvo.cn`（firefox 8 次）—— 国内开源翻译服务端点，疑可直连。
  - `bobtranslate.com`（firefox 2 次）—— 疑 Bob 翻译官网；direct.yaml 现有条目为精确 `DOMAIN,cdn.ripperhe.com`（非主域规则），不构成「已覆盖主域」，故未按兄弟域补录。
  - `gitcode.com`（com.apple.WebKit.Networking 1 次）—— CSDN 旗下代码托管；本仓库无任何 CSDN 域名可作同厂商参照。
  - `www.turingfraud.net`（无进程提示）—— 疑似风控/反欺诈服务，厂商不明。
  - `vsassets.io`（`anthropic.gallery.vsassets.io` / `anthropic.gallerycdn.vsassets.io`，`Code Helper` 各 2 次，来自 2026-10-09 日志）—— 疑似 Visual Studio Marketplace 资产 CDN；`vsassets` 域名本身无产品指向，且 microsoft.yaml 现有条目（`visualstudio.com` / `vscode-cdn.net` / `vscode-unpkg.net`）中无同名可参照项，故不按「同厂商无歧义」补录。
  - 上期遗留未再出现：`mmcdn.com`、`agego.com`、`tracesof.net`、`ethyca.com`、`proigor.com`、`kejitt.top`、`vzuu.com`（保持不落盘）。
- 未归类（沿用历史裁决，不重复提问）：`antpeak.com`、`hibchr.com`、`zorvian.com`（2026-10-04 已判定为无主广告/追踪端点，本次日志未再现）。
- 重复检查：`python3 scripts/find_duplicates.py` 跨文件重复 2 项、文件内 0 项，均为编辑前历史遗留（`DOMAIN-SUFFIX,` 空占位存在于 paypal.yaml / steam.yaml；`DOMAIN-SUFFIX,settings.crashlytics.com` 存在于 direct.yaml / google.yaml），本次新引入 0 项。语法校验：tencent.yaml 通过 `yaml.safe_load`（payload 13 条）。
- 提交前远程有新提交（reject.yaml 自动合并 f9eee7c，+5257 行），工作区干净，已 `git pull --rebase` 快进同步。
- 提交：af26864，已推送 origin/main（推送后 `git rev-list --left-right --count origin/main...HEAD` 输出 `0	0`）。

## 2026-10-08 漏网之鱼归类：xvideos-cdn.com / xvideos.net 归入 pornhub.yaml（自动化运行）

- 数据来源：`log/clashx-meta-log/2026-10-08_09-27-03`（复制自 `~/.config/clash.meta/logs`，含 clashx_core 3 个 + clashx_mihomo + clashx，共 6 个文件）。提取未被本仓库规则覆盖的目标去重后：`match Match` 域名 9 个、裸 IP 0 个；`oc-cn-domain` 域名约 100 个（主要为 `*.edge.mountaintoys.cn` CDN 节点名与 `*.mcdn.bilivideo.cn` 图片缩略图实例名，数量大但主域高度集中）、裸 IP 1 个（`120.53.53.53`）。归并主域后共 18 个待判主域（oc-cn-domain 12 + match Match 6）。
- **本次为无人值守的定时自动化运行，无法执行 skill v2.0.0 强制的 `AskUserQuestion` 确认环节。** 沿用 2026-10-07 约定默认策略：仅补录与「已覆盖主域」同厂商、语义无歧义的兄弟域；其余存疑项一律不落盘，留待人工在会话中确认。
- 已覆盖整批跳过（命中外部 oc-cn-domain 规则集属规则集评估优先级，非规则缺失）：bilibili 系（bilibili.com / biliimg.com / hdslb.com / bilivideo.com / bilivideo.cn / biligame.com → bilibili.yaml）、微信系（weixinbridge.com / qpic.cn / qlogo.cn → wechat.yaml）、mountaintoys.cn → direct.yaml、tencent.com / gtimg.com → tencent.yaml；裸 IP `120.53.53.53` 已由 direct.yaml 中国移动分组 `IP-CIDR,120.53.53.53/32` 覆盖。
- 补录 2 个主域（`pornhub.yaml` 既有 `# === xvideos ===` 分组下追加，沿用该文件「站点主域 + 同名 CDN 域」成组约定，与 pornhub+phncdn / youporn+ypncdn / redtube+rdtcdn 一致）：
  - `DOMAIN-SUFFIX,xvideos-cdn.com` —— 源自 `assets-cdn77.xvideos-cdn.com` / `thumb-cdn77.xvideos-cdn.com` / `thumbs-gcore.xvideos-cdn.com`（firefox 各 6 次），xvideos 自有视频/缩略图 CDN，与已覆盖 `xvideos.com` 同厂商。
  - `DOMAIN-SUFFIX,xvideos.net` —— 源自 `info.xvideos.net`（firefox 1 次），xvideos 备用主域。
- 跳过（历史已判定，不重复添加）：`etahub.com` —— changelog 2026-09-30 已记录其由 reject.yaml 上游收录（GitHub Actions 维护，本地禁止编辑），本次日志再现（firefox 6 次）仍按规则跳过。
- 待人工确认（本次不落盘，粗判依据如下）：
  - `mmcdn.com`（`thumb.live.mmcdn.com`，firefox 12 次）—— live 缩略图 CDN，语义偏成人视频类，但主域与已覆盖的 xvideos 无名称关联，厂商归属无法本地确认。
  - `agego.com`（`myapi.agego.com` / `verifycdn.agego.com`，firefox 各 4 / 1 次）—— `verify*` 子域疑为年龄验证类服务端点，厂商不明。
  - `tracesof.net`（firefox 1 次）—— 语义不明，无产品指向。
  - 上期遗留未再出现的待确认项：`ethyca.com`、`proigor.com`、`kejitt.top`、`vzuu.com`、`static.cloudflareinsights.com`（本次日志未命中，保持不落盘）。
- 未归类（沿用历史裁决，不重复提问）：`antpeak.com`、`hibchr.com`、`zorvian.com` —— 2026-10-04 已由用户判定为无主广告/追踪端点。
- 重复检查：`python3 scripts/find_duplicates.py` 跨文件重复 2 项、文件内 0 项，均为编辑前历史遗留（`DOMAIN-SUFFIX,` 空占位存在于 paypal.yaml / steam.yaml；`DOMAIN-SUFFIX,settings.crashlytics.com` 存在于 direct.yaml / google.yaml），本次新引入 0 项。语法校验：pornhub.yaml 通过 `yaml.safe_load`。
- 提交前远程有新提交（reject.yaml 自动合并 be9033d，+606 行），已按流程 `git stash` → `git pull --rebase` → `git stash pop` 同步。
- 提交：4299b51，已推送 origin/main（推送后 `git rev-list --left-right --count origin/main...HEAD` 输出 `0	0`）。

## 2026-10-07 漏网之鱼归类：zhimg.com / bdstatic.com / gtimg.com 按厂商补录（自动化运行）

- 数据来源：`log/clashx-meta-log/2026-10-07_10-26-33`（复制自 `~/.config/clash.meta/logs`，含 clashx_core 3 个 + clashx_mihomo + clashx，共 6 个文件）。提取未被本仓库规则覆盖的目标去重后：`match Match` 域名 10 个、裸 IP 4 个；`oc-cn-domain` 域名约 100 个（主要为 `*.edge.mountaintoys.cn` CDN 节点名与 `*.mcdn.bilivideo.cn` 图片缩略图实例名，数量大但主域高度集中）、裸 IP 1 个。归并主域后共 27 个待判主域（oc-cn-domain 17 + match Match 10）。
- **本次为无人值守的定时自动化运行，无法执行 skill v2.0.0 强制的 `AskUserQuestion` 确认环节。** 采用保守默认策略：仅补录与「已覆盖主域」同厂商、语义无歧义的兄弟域；其余存疑项一律不落盘，留待人工在会话中确认（见下方「待人工确认」）。
- 已覆盖整批跳过（命中外部 oc-cn-domain 规则集属规则集评估优先级，非规则缺失）：bilibili 系（bilibili.com / bilivideo.com / bilivideo.cn / biliimg.com / hdslb.com / biligame.com → bilibili.yaml）、微信系（weixinbridge.com / qpic.cn / qlogo.cn → wechat.yaml）、jsdelivr.net / mountaintoys.cn / zhihu.com / aikobo.cn / smallstrawberry.com → direct.yaml、baidu.com → baidu.yaml；裸 IP `1.0.0.1` / `1.1.1.1` / `8.8.4.4` / `8.8.8.8` / `120.53.53.53` 均已被现有规则覆盖。
  - **2026-10-17 复查补记**：`sub1.smallstrawberry.com` 当日命中 8 次，但全部是 `(match Match/)` 错误行格式，按 `match Match using` 行提取的流程覆盖不到该格式，导致原条目整条遗漏（既未入已覆盖也未入待人工）。该域 `direct.yaml` 早已覆盖，不影响补录结果；**提取口径必须同时覆盖两种行格式**（已写入 AGENTS.md「changelog 编写约束」统计口径）。
- 补录 3 个主域（均为已覆盖主域的同厂商兄弟域，无歧义）：
  - `direct.yaml`「其他国内站点」分组追加 `DOMAIN-SUFFIX,zhimg.com` —— 知乎图片 CDN（`pic1.zhimg.com` / `pica.zhimg.com` / `picx.zhimg.com` / `static.zhihu.com` 等，firefox 发起），与同组已有 `zhihu.com` 同系。
  - `baidu.yaml` 追加 `DOMAIN-SUFFIX,bdstatic.com` —— 百度静态资源 CDN（`zz.bdstatic.com`），与已有 `baidu.com` 同系。
  - `tencent.yaml` 新增「腾讯静态资源（2026-10-07 漏网之鱼补录）」分组：`DOMAIN-SUFFIX,gtimg.com` —— 腾讯静态资源域名（`docs.gtimg.com` / `docs2.gtimg.com`，由 `WorkBuddy Helper` 进程发起 26/10 次，属腾讯系）。
- 待人工确认（本次不落盘，粗判依据如下）：
  - `ethyca.com`（`bitly.fides-cdn.ethyca.com`，firefox）—— Ethyca 为隐私合规厂商，Fides 为其同意管理 SDK，疑似追踪/合规类，建议归 `proxy.yaml` 或告知 reject.yaml 覆盖情况。
  - `etahub.com`（firefox，66 次）—— 高频访问，域名语义与归属厂商不明。
  - `proigor.com`（`Google Chrome Helper`，1 次）—— 无产品指向。
  - `kejitt.top`（`www.kejitt.top`，firefox，1 次）—— 疑似国内 .top 站点。
  - `vzuu.com`（`vdn3.vzuu.com`，firefox，1 次）—— 疑似网易视频 CDN，`vdn` 子域结构指向视频分发网络。
  - `static.cloudflareinsights.com` —— Cloudflare Web Analytics 埋点端点，分析/追踪类，与 `clarity.ms` 同性质，未核对 reject.yaml（按规定禁止查询）。
- 未归类（沿用历史裁决，不重复提问）：`antpeak.com`、`hibchr.com`、`zorvian.com` —— 2026-10-04 / 2026-10-05 / 2026-10-06 已由用户判定为无主广告/追踪端点。
- 重复检查：`python3 scripts/find_duplicates.py` 跨文件重复 2 项、文件内 0 项，均为编辑前历史遗留（`DOMAIN-SUFFIX,` 空占位存在于 paypal.yaml / steam.yaml；`DOMAIN-SUFFIX,settings.crashlytics.com` 存在于 direct.yaml / google.yaml），本次新引入 0 项。语法校验：direct.yaml、baidu.yaml、tencent.yaml 均通过 `yaml.safe_load`。
- 提交前远程已同步（首次 `git fetch` 因网络瞬时故障报 `SSL_ERROR_SYSCALL`，重试后成功，`git rev-list --left-right --count origin/main...HEAD` 输出 `0	0`）。
- 提交：7ace9e1，已推送 origin/main（推送后同步校验输出 `0	0`）。

## 2026-10-06 漏网之鱼归类：微信主域 weixin.com、aikobo.cn 补录

- 数据来源：`log/clashx-meta-log/2026-10-06_10-20-03`（复制自 `~/.config/clash.meta/logs`，含 clashx_core 与 clashx_mihomo 共 5 个日志文件），提取未被本仓库规则覆盖的目标去重后，`match Match` 3 个（均为已知无主端点）、`oc-cn-domain` 域名约 130 个（主要为 bilibili 系 CDN 的 `*.mcdn.bilivideo.cn` 图片缩略图实例名与 `*.edge.mountaintoys.cn` CDN 节点名，数量大但主域高度集中），归并主域后共 28 个。
- 26 个主域已被现有 `DOMAIN-SUFFIX` 覆盖，整批跳过（命中外部 OpenClash CN 规则集属规则集评估优先级，非规则缺失）：bilibili 系（bilibili.com / bilivideo.com / bilivideo.cn / biliimg.com / hdslb.com / biligame.com → bilibili.yaml）、微信系（weixinbridge.com / qpic.cn / qlogo.cn → wechat.yaml）、中国移动系（10086.cn / chinamobile.com / online-cmcc.cn / cmcc-cs.cn / komect.com / mmarket.com / miguvideo.com→ direct.yaml）、BOSS 直聘系（zhipin.com / bosszhipin.com / kanzhun.com → direct.yaml）、baidu.com → baidu.yaml、zztfly.com → xhs.yaml、mountaintoys.cn → direct.yaml、裸 IP `120.53.53.53` → direct.yaml。
- 经用户裁决补录2 个主域：
  - `wechat.yaml` 新增「微信主域（2026-10-06 漏网之鱼补录）」分组：`DOMAIN-SUFFIX,weixin.com` —— 源自 `shortcloud.weixin.com`（WeChat 进程，4 次，命中 oc-cn-domain 走 DIRECT）。主域为微信官方服务，与文件内已有 `weixinbridge.com` / `qpic.cn` / `qlogo.cn` 同系；用户选择归wechat.yaml 而非 tencent.yaml，理由是保持微信系语义内聚、避免与 tencent.yaml 的精确子域分组冲突。
  - `direct.yaml` 新增「国内招聘 / 生活服务（2026-10-06 漏网之鱼补录）」分组：`DOMAIN-SUFFIX,aikobo.cn` —— 源自 `boss.aikobo.cn`（firefox 发起，仅 1 次）。域名 `boss.*` 子域结构与语义指向国内招聘类服务，用户裁决与 `zhipin.com` / `bosszhipin.com` / `kanzhun.com` 同组归direct.yaml。
- 未归类：`antpeak.com`、`hibchr.com`、`zorvian.com` —— 沿用 2026-10-04 changelog 中用户已作判定（Cloudflare NS + RDAP 无注册商 + 首页 429/空 + 直连超时 + 仅 `Google Chrome Helper` 进程，无主广告/追踪端点），本次不重复提问、不重复收录。
- 重复检查：`python3 scripts/find_duplicates.py` 跨文件重复 2 项、文件内 0 项，均为编辑前历史遗留（`DOMAIN-SUFFIX,` 空占位存在于 paypal.yaml / steam.yaml；`DOMAIN-SUFFIX,settings.crashlytics.com` 存在于 direct.yaml / google.yaml），本次新引入 0 项。语法校验：wechat.yaml、direct.yaml 均通过 `yaml.safe_load`。
- 提交前远程已同步（`git rev-list --left-right --count origin/main...HEAD` 输出 `0	0`），无需 rebase。
- 提交：a04c1a9，已推送 origin/main（推送后同步校验输出 `0	0`）。

## 2026-10-05 漏网之鱼归类：RDAP/证书工具端点、Spacelama、中国移动 IP 补录

- 数据来源：`log/clashx-meta-log/2026-10-05_06-43-41`（复制自 `~/.config/clash.meta/logs`），提取未被本仓库规则覆盖的目标去重后共 63 个（`match Match` 7 个、`oc-cn-domain` 55 个域名 + 1 个裸 IP）。
- oc-cn-domain 55 个域名全部已被现有 `DOMAIN-SUFFIX` 覆盖并整批跳过：bilibili 系（bilibili.com / bilivideo.com / bilivideo.cn / hdslb.com → bilibili.yaml）、微信系（weixinbridge.com / qpic.cn / qlogo.cn → wechat.yaml）、mountaintoys.cn → direct.yaml、zhipin.com → direct.yaml、codebuddy.cn / ardot.tencent.com / galileotelemetry.tencent.com → tencent.yaml。命中外部 OpenClash CN 规则集是规则集评估优先级问题，非规则缺失。
- match Match 归类（全部经用户裁决）：
  - `direct.yaml`新增「域名查询 / RDAP（2026-10-05 漏网之鱼补录）」分组：`verisign.com`（.com注册局 RDAP，`rdap.verisign.com`）、`crt.sh`（证书透明度日志搜索）。两者均为 Agent 执行域名归属查询时curl 产生的流量，与已有 `rdap.org` 同组。
  - `tencent.yaml` 新增 Spacelama 分组：`spacelama.com`（`blog.spacelama.com`，进程 WorkBuddy Helper；用户裁决归属腾讯）。
  - `direct.yaml` 新增「中国移动（2026-10-05 漏网之鱼补录）」分组：`IP-CIDR,120.53.53.53/32,no-resolve`（oc-cn-domain 命中裸 IP，mihomo 内核发起，用户裁决归中国移动）。
  - `rdap.org` 已由 `direct.yaml` 现有 `DOMAIN-SUFFIX,rdap.org` 覆盖，跳过。
- 未归类：`antpeak.com`、`hibchr.com`、`zorvian.com` —— 沿用 2026-10-04 changelog 中用户已作判定（Cloudflare NS + RDAP 无注册商 + 首页 429/空 + 直连超时 + 仅浏览器进程，无主广告/追踪端点），本次不重复提问、不重复收录。
- 重复检查：`python3 scripts/find_duplicates.py` 跨文件重复 2 项、文件内0 项，均为编辑前历史遗留（`DOMAIN-SUFFIX,` 空占位存在于 paypal.yaml / steam.yaml；`DOMAIN-SUFFIX,settings.crashlytics.com` 存在于 direct.yaml / google.yaml），本次新引入 0 项。语法校验：direct.yaml、tencent.yaml 均通过 `yaml.safe_load`。
- 提交前远程有新提交（reject.yaml 自动合并 738cad3），已按流程 stash → pull --rebase → stash pop 同步。
- 提交：e386cbf，已推送 origin/main（推送后 `git rev-list --left-right --count origin/main...HEAD` 输出 `0	0`）。

## 2026-10-05 README 文档整理（手动更新）

- 「使用建议」的「按需引用」与「示例」两条合并去重，删除重复表述。
- 「支持软件」列表补充「其他同类型软件」。
- 规则文件表中 `reject.yaml` 描述由「广告/追踪/恶意软件拦截（自动同步，勿手动编辑）」改为「广告/追踪/恶意软件拦截（推荐设置reject）」。
- 清理「反馈」段落前多余空行。
- 提交 4449d1b，已推送 origin/main。

## 2026-10-04 漏网之鱼归类：字节海外/ 运营商 / WPS / 腾讯等域名按厂商补录

- 数据来源：`log/2026-10-04_10-20-36`（复制自 `~/.config/clash.meta/logs`），提取未被本仓库规则覆盖的目标去重后共 204 个（`match Match` 18 个、`oc-cn-domain` 186 个），归并主域后为 54 个主域。
- match Match 归类：
  - `bytedance-global.yaml` 新增 TikTok 分组：`tiktok.com`（libraweb-sg.tiktok.com）、`ttwstatic.com`（TikTok 登录站点静态资源）、`byteoversea.com`（字节海外 SDK，mssdk-sg / mon-va 子域）；新增海外埋点分组 `bytedapm.com`、`ibytedapm.com`（字节 APM 埋点）；`Trae AI IDE` 分组追加 `traecdn.ai`（Trae 海外 CDN，lf16-web-neutral.traecdn.ai）。
  - `antpeak.com`、`hibchr.com`、`zorvian.com` **未归类**：三者均为 Cloudflare NS（ALEC/MARGE）、注册信息完全隐私保护、RDAP 无注册商与实体信息、首页 429 或空响应、直连超时，进程均为 `Google Chrome Helper` 且无产品指向，判定为无主广告/追踪类端点，无法确认业务归属，不入规则文件。
- oc-cn-domain 归类（`trae.ai` 等已被现有 `DOMAIN-SUFFIX` 覆盖的主域整批跳过）：
  - `direct.yaml` 新增中国移动分组（2026-10-04）：`10085.cn`、`5gnewcall.cn`、`cmicapm.com`（urlscan 记录 data.cmicapm.com 属China Mobile Group Guangdong）、`cmicrwx.cn`（注册人为中移互联网有限公司）、`gmcc.net`、`migu.cn`（咪咕）；新增金山办公 WPS 分组：`wps.cn`、`wpscdn.cn`、`qwps.cn`、`ksosoft.com`、`ksord.com`（进程 wpscloudsvr / wpsoffice，shuc-other.ksord.com 出现 104 次）；新增国内招聘/生活服务分组：`zhipin.com`、`bosszhipin.com`、`kanzhun.com`（BOSS 直聘系）、`c-ctrip.com`（携程图片CDN）；新增域名查询分组 `ipip.net`。
  - `bytedance.yaml` 新增字节系图片/对象存储 `bytetos.com`、`byteacctimg.com`（账号头像图片），新增 MarsCode 分组 `marscode.cn`。
  - `tencent.yaml` 新增 `codebuddy.cn`（CodeBuddy 下载源）、`ardot.tencent.com`、`galileotelemetry.tencent.com`（伽利略遥测）；未使用 `DOMAIN-SUFFIX,tencent.com` 主域，避免与 hk-bank.yaml 的 `tpns.hk.tencent.com` 分组语义冲突。
  - `google.yaml` 核心域名分组新增 `google.cn`。
  - `clarity.ms`未添加：2026-10-01 记录该域已由 reject.yaml 上游收录，重复添加无意义。
- 重复检查：`python3 scripts/find_duplicates.py` 退出码 1，报告仅剩历史遗留 2 项（`DOMAIN-SUFFIX,` 占位行存在于 paypal.yaml / steam.yaml；`DOMAIN-SUFFIX,settings.crashlytics.com` 存在于 direct.yaml / google.yaml），本次编辑新引入 0 项。语法校验：bytedance / bytedance-global / direct / google / microsoft / tencent 六个文件均通过 `yaml.safe_load`。
- 提交：4388806（主提交）、84c8283（回退 clarity.ms），已推送 origin/main。

## 2026-10-01 漏网之鱼归类：larksuite.com / longbridge.cn 补录

- `DOMAIN-SUFFIX,larksuite.com` 新增至 `bytedance-global.yaml`（Lark 国际版主域，与已有国内 feishu.cn 相对；源自 2026-10-01 日志 oc-cn-domain 命中）。
- `DOMAIN-SUFFIX,longbridge.cn` 新增至 `hk-broker.yaml`（长桥证券国内版主域，与已有 longbridge.com 相对）。
- `clarity.ms`（微软 Clarity Web Analytics）未收录：reject.yaml 上游已收录（分析/追踪类），与 jpush/jiguang 同例不重复添加。
- 重复检查：larksuite.com、longbridge.cn 无跨文件/文件内重复；microsoft.yaml 语法校验通过。
- 附带：changelog.md 取消 git 跟踪、改为纯本地维护（仓库先例为 AGENTS.md / CLAUDE.md，见 244a7bd）；`.trae/`（Trae IDE 本地配置，指向 .agents/skills 的符号链接）加入 .gitignore。

## 2026-10-02 漏网之鱼归类：字节/运营商/商汤等域名按厂商补录

- 数据来源：`log/clashx-meta-log/2026-10-02_09-08-47`（复制自 `~/.config/clash.meta/logs`），提取未被本仓库规则覆盖的目标去重后：`match Match` 3 个、`oc-cn-domain` 约 160 个。
- match Match（3 个）：
  - `githubstatus.com` → `github.yaml`（GitHub 状态页，RDAP 注册商 MarkMonitor、NS 为 GitHub 惯用 NS1/AWSDNS）。
  - `packagecontrol.io` → `direct.yaml`（Sublime Text Package Control 插件仓库，发起进程 plugin_host-3.8 即 Sublime 插件宿主；托管于 Linode，可直连）。
  - `agents.sh` 未归类：`.sh` gTLD，GoDaddy 注册、Cloudflare NS，无有效注册实体信息，进程 firefox 无产品指向，归属不明。
- oc-cn-domain 归类：
  - `direct.yaml` 新增中国移动分组：`10086.cn`、`chinamobile.com`、`online-cmcc.cn`、`cmcc-cs.cn`、`komect.com`（移动爱家平台）、`mmarket.com`（移动 MM 应用商场）、`miguvideo.com`（咪咕视频）；中国电信分组：`189.cn`；开发者服务：`dcloud.net.cn`（DCloud/uni-app）、`packagecontrol.io`；其他国内站点：`telefen.com`（归属未明，CDN CNAME 指向 ctzcdn.cn 中国电信 CDN，oc-cn-domain 判为国内可直连）。
  - `xhs.yaml` 替换占位行：新增 `zztfly.com` —— 小红书 RedNote 遥测端点（Citizen Lab 报告确认 upc.zztfly.com / log-auth.zztfly.com 为 RedNote 追踪域名），该文件由占位转为实规则，README 描述同步更新。
  - `direct-ai.yaml` 新增商汤分组：`sensenova.cn`（日日新大模型 SenseNova）、`sensecore.cn`、`sensecoreapi.cn`（商汤大装置 SenseCore AI 云）。
  - `tencent.yaml` 新增腾讯云分组：`myqcloud.com`（腾讯云 VOD/CDN，license.vod2.myqcloud.com）。
  - `alibaba.yaml` 高德分组追加 `amap.com`（高德地图主域，与已有 autonavi.com 并存）。
- 已在 reject.yaml 收录（未重复添加）：`jpush.cn`、`jiguang.cn`（极光推送，上游广告/追踪列表已收录，为保持无新增重复不在 direct.yaml 重复）。
- 已覆盖（跳过）：bilibili 系（bilibili.com/bilivideo.com/bilivideo.cn/hdslb.com/biliimg.com/biligame.com）、feishu 系（feishu.cn/zijieapi.com/doubao.com/bytedance.com/bdurl.net/larkoffice.com）、微信系（qpic.cn/qlogo.cn/weixinbridge.com）、baidu.com 等主域已收录的众多子域。
- 重复检查：跨文件重复 63 项（历史基线），本次编辑新引入的 2 项（jpush.cn、jiguang.cn 与 reject.yaml 重复）已删除归零；文件内重复 0。github / direct / xhs / tencent / alibaba / direct-ai 六文件 YAML 语法校验通过。

## 2026-09-30 漏网之鱼归类：2026-09-30 日志 match Match 域名补录

- 数据来源：`log/clashx-meta-log/2026-09-30_08-53-16`、`log/clashx-meta-log/2026-09-30_10-24-24`、`log/clashx-meta-log/2026-09-30_10-40-59`（复制自 `~/.config/clash.meta/logs`），提取未被本仓库规则覆盖的目标去重后共 114 个（match Match 16 个、oc-cn-domain 98 个）。
- match Match 处理（16 个域名）：
  - 已覆盖（跳过）：`app/dl/feed.zoro.build` — `direct.yaml` 已有 `DOMAIN-SUFFIX,zoro.build`；`etahub.com`、`static.cloudflareinsights.com` — `reject.yaml` 已收录（GitHub Actions 维护，本地禁止编辑）。
  - NXDOMAIN 不归类：`investsmatters.com` — DNS 查询返回 NXDOMAIN（域名已失效），发起进程 Trae CN Helper，无法确认归属。
  - 新增 `proxy.yaml`：`nube.sh`（Nube Cloud，香港 VPS/云服务商，AS138997，注册商隐私保护但 LowEndTalk 公开信息确认归属 Nube Hong Kong Limited）；`pynesys.io`、`pynecore.org`（PyneSys LLC，Pine Script 兼容的 Python 交易框架，pynecore.org 为开源文档站，pynesys.io 为 API 服务，发起进程 firefox）。
  - 新增 `proxy-ai.yaml`：`jina.ai`（Jina AI Reader API，r.jina.ai 为 URL→Markdown 转换端点，属 AI 基础设施服务，发起进程 curl）。
- oc-cn-domain 处理（98 个域名）：全部已被现有 DOMAIN-SUFFIX 规则覆盖（bilibili.com、bilivideo.com、bilivideo.cn、hdslb.com、biliimg.com、biligame.com → bilibili.yaml；feishu.cn、bytedance.com、zijieapi.com、byteimg.com、doubao.com、bdurl.net、trae.cn、trae.com.cn、mchost.guru、larkoffice.com → bytedance.yaml；larksuite.com → bytedance-global.yaml；autonavi.com → alibaba.yaml；qpic.cn → wechat.yaml；clarity.ms → microsoft.yaml；longbridge.cn → hk-broker.yaml；mountaintoys.cn → direct.yaml）。命中外部 oc-cn-domain 规则集是 Clash 配置中规则集评估优先级问题，非规则缺失。
- 未归类：`investsmatters.com`（NXDOMAIN）；`monitor_browser`（伪域名，脚本已过滤）。
- 重复检查：63 项跨文件重复均为历史遗留（多为与 reject.yaml 重复），本次新增 4 条规则无重复；文件内重复 0。`proxy.yaml`、`proxy-ai.yaml` YAML 语法校验通过。

## 2026-09-30 漏网之鱼归类：2026-09-29 日志域名按厂商补录，新增 baidu.yaml

- 数据来源：`log/clashx-meta-log/2026-09-29_09-24-20`、`log/clashx-meta-log/2026-09-29_11-08-18`（复制自 `~/.config/clash.meta/logs`），match Match 域名 10 个 + 裸 IP 11 个，oc-cn-domain 域名去重后约 250 个。
- match Match 处理（多为滞后命中，不重复添加）：
  - `dl.ccswitch.io` 已由 `proxy-ai.yaml` 的 `ccswitch.io` 覆盖；`firefox-portal-detection.com` 已由 `firefox.yaml` 覆盖；`split-tool.com`、`x2/ye/ye1.i.lencr.org`、`*.lambda-url.us-west-2.on.aws` 已由 `proxy.yaml` 的 `split-tool.com`/`lencr.org`/`on.aws` 覆盖——均为 09-29 00:36 提交（cc882ff）后客户端规则未刷新产生的滞后命中。
  - 11 个 `17.57.145.x` 裸 IP（进程 apsd = Apple 推送）已由 `apple.yaml` 现有 `IP-CIDR,17.57.145.0/24` 覆盖。
  - 新增 3 个 RDAP 域名查询端点归入 `direct.yaml`「域名查询 / RDAP」分组（发起进程 curl）：`rdap.org`（IANA 引导）、`identitydigital.services`（Identity Digital 注册局）、`publicinterestregistry.org`（.org 注册局 PIR）。
- oc-cn-domain 归类（按主域归并，命中子域众多不逐一列出）：
  - `bilibili.yaml` += `biliimg.com`、`bilivideo.cn`（mcdn CDN）、`biligame.com`、`solseed.cn`（`upos-` 前缀与 B 站 CDN 命名一致，CNAME 链入移动 `cdn.10086.cn`，判定为 B 站视频 CDN）。
  - `bytedance.yaml` += `zijieapi.com`、`byteimg.com`、`volces.com`、`volccdn.com`（火山引擎）、`larkoffice.com`（飞书）、`trae.cn`、`trae.com.cn`、`mchost.guru`（Trae CN 及其 API CDN；Trae 为字节 AI IDE，Trae 国际版先例 `trae.ai` 在 `bytedance-global.yaml`）。
  - `tencent.yaml` += `qq.com`、`qq.com.cn`、`workbuddy.cn`、`tencentbuddy.com`（WorkBuddy 经查证为腾讯云 CodeBuddy 团队办公 Agent，`workbuddy.ai` 海外版先例在 `tencent-global.yaml`；`tencentbuddy.com` 注册商为腾讯 DNSPod）。
  - `wechat.yaml` += `qlogo.cn`（升级替换原 `wx.qlogo.cn`）、`qpic.cn`、`weixinbridge.com`（微信图片 CDN 与 JSBridge）。
  - `alibaba.yaml` += `taobao.com`、`tmall.com`、`alibaba.com`、`alibaba-inc.com`、`alicdn.com`、`aliyun.com`、`autonavi.com`（高德）。
  - `direct-ai.yaml` += `deepseek.com`（国内可直连 AI，库内原无覆盖）。
  - `direct.yaml` += `koolcenter.com`、`linkease.com`、`istoreos.com`、`ddnsto.com`（路由器固件 / NAS 生态）、`zhihu.com`、`mountaintoys.cn`（国内 CDN 边缘节点，注册归属未查明，OpenClash CN 规则集已判为国内可直连）。
  - 新建 `baidu.yaml` += `baidu.com`（百度为大型互联网公司，按规范使用独立规则文件），README 规则表同步（新增 baidu 行、更新 alibaba / bytedance 描述）。
- 未归类：`monitor_browser`（Trae 伪域名，脚本已过滤）；`feishu.cn`、`bilibili.com`、`hdslb.com`、`bilivideo.com`、`b23.tv`、`doubao.com`、`bytedance.com`、`bdurl.net` 等主域已收录。
- 重复检查：62 项跨文件重复均为历史遗留（与本次编辑无关），文件内重复 0，本次新增规则无重复；全部被编辑文件 YAML 语法校验通过。

## 2026-09-29 新增 ModelScope：alibaba.yaml / alibaba-global.yaml 替换占位行

- `DOMAIN-SUFFIX,modelscope.cn` 新增至 `alibaba.yaml`，`DOMAIN-SUFFIX,modelscope.ai` 新增至 `alibaba-global.yaml`，两个文件原 `DOMAIN-SUFFIX,` 无效占位行均已替换。
- `modelscope.ai` 原已存在于 `direct-ai.yaml`，按"大厂 AI 优先归入厂商文件"规则从 `direct-ai.yaml` 删除，仅在 `alibaba-global.yaml` 保留。
- 重复检查跨文件重复数保持 62（无新增重复，均为既有项），YAML 语法校验通过。

## 2026-09-29 漏网之鱼归类：trae.ai 归入 bytedance-global.yaml

- 数据来源：`log/clashx-meta-log/2026-09-28_08-21-26/clashx_29_00-40-06.log`，提取落入兜底 `match Match` 的域名去重后共 5 个：`api.trae.ai`、`grow-normal.trae.ai`、`monitor_browser`、`x2.i.lencr.org`、`ye1.i.lencr.org`。
- `DOMAIN-SUFFIX,trae.ai` 新增至 `bytedance-global.yaml`，替换原 `DOMAIN-SUFFIX,` 无效占位行（Trae 为字节跳动 AI IDE，`.ai` 为海外版主域，RDAP 查询注册商 GoDaddy 隐私保护，日志进程上下文为 Electron/Trae IDE）；同步更新 README 规则表描述。
- `lencr.org`（Let's Encrypt OCSP/CRL 端点，Cloudflare 注册）今日已补录至 `proxy.yaml`，本次直接沿用，不再重复添加至 `direct.yaml`。
- `monitor_browser` 为本地伪域名（Trae CN Helper 内部监控），非真实域名，不归类。
- 重复检查跨文件重复数由 63 降至 62（均为本次编辑前已存在的重复），`bytedance-global.yaml` YAML 语法校验通过。

## 2026-09-29 去重：youtu.be、ytimg.com 仅保留在 youtube.yaml

- `DOMAIN-SUFFIX,youtu.be`、`DOMAIN-SUFFIX,ytimg.com` 此前同时存在于 `google.yaml`、`proxy.yaml`、`youtube.yaml`，现按服务归属仅在 `youtube.yaml` 保留，从另外两个文件删除。
- 重复检查跨文件重复数由 64 降至 62，两个被编辑文件 YAML 语法校验通过。

## 2026-09-29 find_duplicates.py 退出码反映重复检查结果

- 脚本原先无论是否存在重复都以退出码 0 结束，无法在 shell / CI 中作为门禁；现改为：**无重复退出 0，存在跨文件或文件内重复退出 1**（两种情况下报告均照常生成）。
- 终端新增重复数量汇总输出（跨文件重复规则数、文件内重复条目数）。
- 同步更新 `scripts/README.md` 与本地 `AGENTS.md` 的自检闭环说明。

## 2026-09-29 scripts/duplicates.json 取消版本跟踪并加入 .gitignore

- `find_duplicates.py` 生成的 `scripts/duplicates.json` 体积约 17MB 且为可随时再生成的本地产物，改用 `git rm --cached` 取消跟踪（本地文件保留），并在 `.gitignore` 中忽略。
- `scripts/DUPLICATES.md` 仍保留版本跟踪；同步更新 `scripts/README.md` 说明。

## 2026-09-29 scripts 目录补充 README，重复报告输出路径移至 scripts/

- 新增 `scripts/README.md`：说明 `find_duplicates.py`、`merge_reject_from_loyalsoldier.py`、`normalize_yaml_comments.py` 三个脚本的用途、用法、输出产物、运行目录要求及与每日 GitHub Actions 的关系。
- `find_duplicates.py` 生成的 `DUPLICATES.md`、`duplicates.json` 由仓库根目录改为输出到脚本所在的 `scripts/` 目录（`Path(__file__).parent`），扫描范围仍为仓库根目录。
- 已通过 `git mv` 将现有两份报告迁移至 `scripts/`，保留重命名历史。

## 2026-09-29 漏网之鱼日志归类（log/ 子目录 clashx 日志全量提取）

数据来源：`log/` 下 19 个子目录中的 clashx_*.log 与 clashx_mihomo.log，提取落入兜底 `match Match`（漏网之鱼）规则的目标，去重后共 **183 个**（域名 169 + 裸 IP 14）。经 whois 归属查询与进程上下文核对后分类如下：

### tencent-global.yaml（腾讯海外 AI）
- `workbuddy.ai`（www.workbuddy.ai 884 次，WorkBuddy AI 主站）
- `codebuddy.ai`（www / download，CodeBuddy 国际版）

### apple.yaml
- `IP-CIDR,17.57.145.0/24`（apsd 推送）
- `IP-CIDR,17.253.0.0/16`（timed NTP 时间同步）

### google.yaml
- `google.co.jp`（www / accounts，DOMAIN-SUFFIX,google.com 不覆盖日本 ccTLD）
- `a.run.app`（Cloud Run，同时覆盖原 antigravity 更新器子域）

### microsoft.yaml
- `playwright.dev`（cdn.playwright.dev）

### firefox.yaml
- `mozilla-backup.org`（aus5 / firefox-settings / content-signature / versioncheck 等）
- `firefox-portal-detection.com`（captive portal 探测）

### meta.yaml
- `facebook.net`（connect.facebook.net）

### crypto.yaml
- `hyperliquid.xyz`（app / api-ui）
- `coingecko.com`、`coinyep.com`（行情数据）
- `web3modal.org`、`privy.io`、`magic.link`（Web3 钱包/认证）

### proxy-ai.yaml
- `newapi.ai`、`newapi.pro`（NewAPI 网关文档）
- `parallel.ai`（search）、`cua.ai`、`keenable.ai`、`flova.ai`、`lobehub.com`、`manus.space`、`agentlane.com`、`ccswitch.io`、`skills.sh`、`skill-history.com`、`browse.sh`

### github.yaml
- `star-history.com`（api）

### fin-media.yaml
- `sec.gov`（美国证监会）
- `tradingcode.net`、`trading-strategies.academy`（交易学习）
- `biggo.com`（finance.biggo.com 比价）

### bytedance.yaml
- `visactor.io`（字节开源可视化）

### hk-broker.yaml
- `wbrks.com`（长桥 CDN，Longbridge Pro SG Helper 进程确认；与已有 wbkrs.com/lbkrs.com 同族）
- `usmartglobal.com`（hk.usmartglobal.com，uSMART）

### us-broker.yaml
- `ibkr.com`（t.ibkr.com，盈透）

### streaming.yaml
- `live-video.net`、`twitchcdn.net`、`pscp.tv`（Twitch 视频分发）

### proxy.yaml
- 证书验证：`lencr.org`（Let's Encrypt OCSP，ye/ye1/ye2/x1/x2）、`crt.sectigo.com`、`ocsp.comodoca4.com`（trustd 系统证书校验；本机直连测试受 TUN 干扰无法确认可直连，先按代理处理）
- 开发者工具：`pythonhosted.org`（PyPI 文件）、`astral.sh`（uv）、`open-vsx.org`（CodeBuddy CN 扩展仓库）、`rgpub.io`
- 文档/状态页平台：`gitbook.io`、`statuspage.io`
- AWS：`awswaf.com`、`on.aws`
- 网站功能组件：`easychat.co`、`omnichat.ai`、`smartlook.cloud`（smartlook.com 已在 reject）、`cdn-ukwest/privacyportal-uk.onetrust.com`、`cdn.cookielaw.org`、`cmp.osano.com`、`cdp.customer.io`、`blacklist.tampermonkey.net`（均为精确 DOMAIN，避免遮蔽 reject 中的追踪子域）
- Docker：`prodregistryv2.org`（registry 别名）
- Riot：`lolesports.com`
- 杂项站点：`manyvids.com`（成人）、`numuki.com`（游戏）、`printfriendly.com`、`split-tool.com`、`xiaowan.hk`、`cdnfonts.com`、`bootstrapcdn.com`、`sublimetext.com`、`sublimehq.com`、`gfis.info`、`aisecmatrix.org`、`api.sunbreak.com`、`cvs.prohost.org`

### direct.yaml
- `60s-api.viki.moe`（docs，实测直连 200）
- `cdn.ripperhe.com`（Bob 翻译作者 CDN）
- `IP-CIDR,192.0.32.59/32`（whois.iana.org，本机 whois 命令）

### reject.yaml（手动补录段，未改动上游条目；该做法已于后续废止——reject.yaml 现由 GitHub Actions 每日自动合并独占维护，禁止人工编辑、禁止查询核对）
- `hibchr.com`、`antpeak.com`、`zorvian.com`、`premzon.com`（NameCheap+Cloudflare 无主体、Chrome 后台加载的疑似追踪域名，如误杀可从该段删除）

### 跳过项（日志时间早于规则更新，现已被 reject.yaml 覆盖）
`etahub.com`、`analytics.tiktok.com`、`analytics-ipv6.tiktokw.us`、`appier.net`、`go-mpulse.net`、`akstat.io`、`siteintercept.qualtrics.com`、`sdk-api-v1.singular.net`、`browser-intake-datadoghq.com`、`cloudflareinsights.com`、`cdn.debugbear.com`、`a.tampermonkey.net`、`smartlook.com`、`beyondwickedmapping.org`、`featureassets.org`、`ingesteer.services-prod.nsvcs.net`、`gssprt.jp`、`player.stats.live-video.net`

### 未处理裸 IP（任播/云厂商 IP，加 /32 属过拟合，暂不处理）
Fastly（151.101.0/64/128/192.223）、Cloudflare（104.21.17.214、172.67.178.84）、AWS（35.84.53.85、44.233.186.238、52.37.99.5、54.151.0.246）、阿里云（47.243.118.180）、腾讯云（43.160.158.125）、192.34.234.30、203.119.87.74

验证：16 个文件 `yaml.safe_load` 全部通过；`find_duplicates.py` 无新增跨文件重复；覆盖率审计 169/169 域名已覆盖。
