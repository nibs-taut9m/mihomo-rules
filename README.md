# mihomo-rules
## Personal collection — for private use only.

这份规则集按软路由 mihomo 配置里用到的 rule-providers 整理，发布在 [nibs-taut9m/mihomo-rules](https://github.com/nibs-taut9m/mihomo-rules)。

快照日期：2026-12-11（America/Los_Angeles）

## 目录

- `classical/`：完整经典规则（YAML）。含域名、IP，以及无法写入 mrs 的条目。`behavior: classical`，`format: yaml`。
- `domain/`：域名规则的 YAML 与官方/转换后的 MRS。`behavior: domain`。
- `ipcidr/`：IP 规则的 YAML 与官方/转换后的 MRS。`behavior: ipcidr`。
- `upstream/`：公共 geo 名单的原始备份（QuixoticHeart/rule-set、MetaCubeX/meta-rules-dat），保留官方文件名和二进制 mrs。
- `shadowrocket/`：与上述规则组对应的 Shadowrocket `.list`（不含策略）。在配置里用 `RULE-SET` 引用，并自行指定 DIRECT / PROXY / REJECT。

mihomo 的 `.mrs` 目前只支持 `domain` 和 `ipcidr`，不支持 `classical`。混合组的完整名单仍在 `classical/组名.yaml`（Shadowrocket 列表也由此转换）。运行配置不要用一条 classical `RULE-SET` 把域名和 IP 绑在同一条顺序里：排在前面的组会先用 IP-CIDR 命中，后面组的域名没有机会。TikTok 的 `tiktokcdn-us.com` 等主机经常落在 Akamai / Fastly，不在 bytedance 的官方网段里；x、meta 的地址段若写在 bytedance 域名之前，连接会进 x 或 meta，而不是 🎵 bytedance。

推荐按 `config-snippet.yaml` 引用：

1. 先引用 `domain/组名.mrs`（`behavior: domain`）。
2. 各产品域名都匹配完之后，再引用 `ipcidr/组名.mrs`（`behavior: ipcidr`；没有 IP 的组跳过）。`bytedance` 的域名必须在 `x`、`meta` 的 IP 之前。
3. 下面两条写不进 mrs，片段里按原策略内联：
   - apple: DOMAIN-KEYWORD,apple.com.edgekey.net
   - onedrive: DOMAIN-KEYWORD,-my.sharepoint.com

## 公共 geo 备份

下列公共 geo 名单使用与 rule-providers 相同的名称，便于直接引用：

- `fakeipfilter-domain` ← QuixoticHeart `fake-ip-filter`
- `cn-domain` ← QuixoticHeart `cn`
- `private-domain` ← MetaCubeX geosite `private`
- `private-ip` ← MetaCubeX geoip `private`
- `cn-ip` ← MetaCubeX geoip `cn`

原始文件和校验和见 `upstream/SNAPSHOT.txt`。这些名单的版权归原项目，本仓库只做备份。

## 配置要点

- `copilot` 必须写在 `github` 前面，否则 Copilot 专用主机会被 GitHub 后缀规则提前匹配。
- `-cn` 组默认走 DIRECT。
- `vpn-by-google` 必须写在 `youtube`、`google` 前面。
- 所有更具体的规则组先匹配；然后是 `cn-domain`、`cn-ip`，再是 `gfw-common`，最后是 `MATCH`（🐟 漏网之鱼）。
- Apple 更细的组须写在 `apple` 前面，建议顺序：`apple-private-relay`、`apple-intelligence`、`apple-news`、`apple-tv`、`apple-music`、`apns`、`apple-cn`、`apple`。
- `stun-webrtc`、`ads-trackers` 建议保持在最前并 REJECT。
- 产品域名（`domain/`）先于各产品的 IP-CIDR（`ipcidr/`）。`cursor` 紧挨在 `x` 前面。`bytedance` 域名写在 `x`、`meta` 的 IP 之前。只换远程规则文件、本地仍是「x → telegram → meta → bytedance」这种整组 classical 顺序时，TikTok 还会进 x 或 meta。
- `roblox` 在产品域名段，写在 `cn-domain` 之前。
- 软路由打开 sniffer，并设 `override-destination: true`（mihomo 1.19 写法在 `config-snippet.yaml`）。该项为 false 时，日志里的 SNI 往往不参与匹配，规则仍看真实目的 IP。不要把 Akamai / Fastly 网段补进 bytedance、x 或 meta。
- `private-ip` 是 MetaCubeX geoip `private` 的原样备份（`upstream/` 与 `ipcidr/private-ip.*` 都保留 `198.18.0.0/15`）。这段也是常见 Fake-IP，mihomo 默认 `198.18.0.1/16` 落在其中。不要写 `RULE-SET,private-ip,DIRECT`，否则会直连 `198.18.x.x` 并 i/o timeout。片段用 `AND` / `NOT` 排除该段，其余私网地址仍 DIRECT。这是 MetaCube 本地规则，不是远程 provider 能单独完成的。若启用了 `fake-ip-range6`，该前缀落在备份里的 `fc00::/7` 内，把实际前缀同样放进 `NOT`；不要为了 Fake-IP 删掉整段 `fc00::/7`（局域网 ULA）。
- 引用示例（把仓库名按实际情况替换；下列默认仓库名为 `mihomo-rules`，分支为 `main`）。域名规则在前，x 的 IP 在后：

```yaml
rule-providers:
  bytedance-domain:
    type: http
    interval: 86400
    behavior: domain
    format: mrs
    url: https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/domain/bytedance.mrs
    path: ./rule_provider/bytedance_domain
  x-ip:
    type: http
    interval: 86400
    behavior: ipcidr
    format: mrs
    url: https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/ipcidr/x.mrs
    path: ./rule_provider/x_ip

rules:
  - RULE-SET,bytedance-domain,🎵 bytedance
  - RULE-SET,x-ip,x,no-resolve
```

更完整的 `sniffer`、`rule-providers` 和 `rules` 片段见 `config-snippet.yaml`。不要把带密钥的主配置上传到仓库。在 MetaCube 里套用片段时，删掉原来的整组 classical `RULE-SET`（尤其是 x、meta、bytedance），改用片段里的域名规则和 IP 规则，并套用其中的 sniffer 与 private-ip 写法。

## Shadowrocket

`shadowrocket/` 提供与 mihomo 规则组同名的 `.list` 文件，由本仓库 2026-12-11（America/Los_Angeles） 快照转换而来，不是新的来源。列表只含匹配条件，不含 `PROXY` / `DIRECT` / `REJECT`；策略请在自己的 Shadowrocket 配置里指定。

引用地址（把组名换成实际文件名；分支为 `main`）：

    https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/组名.list

例如：

    https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/stun-webrtc.list

在 `[Rule]` 段用 `RULE-SET` 引入。把下面的 `PROXY` 换成你自己的策略组即可：

```
[Rule]
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/stun-webrtc.list,REJECT
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/ads-trackers.list,REJECT
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/private-domain.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/private-ip.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/valve-cn.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/valve.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/apple-private-relay.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/apple-intelligence.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/apple-news.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/apple-tv.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/apple-music.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/apns.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/apple-cn.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/apple.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/notability.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/bytedance.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/cursor.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/x.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/telegram.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/meta.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/crypto.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/copilot.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/github.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/anthropic.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/openai.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/onedrive.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/microsoft-cn.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/microsoft.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/vpn-by-google.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/youtube.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/google.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/discord.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/twitch.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/roblox.list,PROXY
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/cn-domain.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/cn-ip.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/nibs-taut9m/mihomo-rules/main/shadowrocket/gfw-common.list,PROXY
FINAL,PROXY
```

顺序要点与 mihomo 配置相同：

- `stun-webrtc`、`ads-trackers` 建议保持在最前并 REJECT。
- `copilot` 必须写在 `github` 前面，否则 Copilot 专用主机会被 GitHub 后缀规则提前匹配。
- `-cn` 组默认走 DIRECT。
- `vpn-by-google` 必须写在 `youtube`、`google` 前面。
- 所有更具体的规则组先匹配；然后是 `cn-domain`、`cn-ip`，再是 `gfw-common`，最后是 `MATCH`（🐟 漏网之鱼）。
- Apple 更细的组须写在 `apple` 前面，建议顺序：`apple-private-relay`、`apple-intelligence`、`apple-news`、`apple-tv`、`apple-music`、`apns`、`apple-cn`、`apple`。
- `cursor` 紧挨在 `x` 前面。`roblox` 在产品域名段，写在 `cn-domain` 之前。
- `bytedance` 写在 `x`、`meta` 前面。列表里同时有域名和 IP，后写的 TikTok 域名打不过先命中的 x / meta 地址段。telegram 仍紧挨 x、meta。
- `private-ip.list` 仍是上游 geo 备份的转换，含 `198.18.0.0/15`。mihomo / MetaCube 不要对这段 DIRECT，用 `config-snippet.yaml` 里的 `AND` / `NOT`。

`fakeipfilter-domain.list` 是公共 geo 备份的转换结果，对应 mihomo 里的 Fake-IP 过滤名单，不是默认分流规则；源名单中 29 条带中间通配符的条目无法用 Shadowrocket 的 DOMAIN / DOMAIN-SUFFIX / DOMAIN-KEYWORD 忠实表达，已省略。
