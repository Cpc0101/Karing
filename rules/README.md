# 广告拦截规则集

针对 **优酷 / 腾讯视频 / 爱奇艺 / 芒果TV** 四个 App 的定向广告拦截规则，共 **245 条域名**，从 [anti-AD](https://github.com/privacy-protection-tools/anti-AD)（MIT）中抽取并按类别重组。

| 文件 | 用途 |
|---|---|
| `ads-cn.txt` | AdGuard / AdGuard Home / DNS 类工具的过滤语法（`\|\|domain^`） |
| `ads-cn.json` | sing-box rule-set 格式，供 Karing / sing-box 直接引用 |
| `karing-config.json` | **完整 sing-box 配置**（Karing 会因无节点拒绝，仅作参考） |
| `ads-cn.srs` | 编译后的二进制规则集（Karing 只认这个格式） |
| `v2box-xray-routing.json` | Xray 路由片段，V2Box / Xray 系客户端用 |
| `v2box-config-template.json` | 完整 Xray 配置模板，广告域名走 blackhole |


## 规则构成

| 类别 | 条数 | 说明 |
|---|---|---|
| 平台自有广告 / 统计域名 | 141 | `ad.m.iqiyi.com`、`ad.mobile.youku.com`、`cupid.iqiyi.com`、`tpa-hcdn.iqiyi.com` 等 |
| 腾讯广告 · 广点通 | 3 | `gdt.qq.com`、`e.qq.com`、`ad.qq.com` |
| 第三方广告联盟 | 101 | 穿山甲（`snssdk.com`）、Mintegral、友盟、TalkingData、阿里妈妈、快手联盟等 |

已排除 `passport` / `login` / `pay` / `vip` / `auth` / `sso` 这类一旦拦截就会导致登录失败的域名。

## 效果预期（重要，别抱错期待）

| 广告类型 | 能否拦 | 原因 |
|---|---|---|
| App 开屏广告 | ✅ 多数能 | 素材与上报走独立广告域名 |
| 信息流 / 横幅 / 插屏 | ✅ 大部分能 | 广告 SDK 独立域名 |
| 暂停广告、弹窗 | ⚠️ 部分能 | 视实现方式 |
| **正片前贴片（60–120 秒）** | ❌ 拦不住 | 服务端与正片拼接在同一条 m3u8 / 同一 CDN 域名，拦了就是黑屏 |

## 用法一：Karing（推荐）

### 1. 导入规则集

打开 Karing → **设置** → **常用规则集** → 添加自定义规则集，填入：

```
https://raw.githubusercontent.com/Cpc0101/Karing/main/rules/ads-cn.json
```

若菜单名与你的版本不一致，找「分流规则 / 规则集 / 常用规则集」这一类入口即可。

> **注意：本仓库是私有库。** `raw.githubusercontent.com` 对私有库需要 token，Karing 取不到。
> 二选一：
> - 把仓库改为 Public（GPL-3.0 项目，本来也应当公开源码），raw 链接即可直接订阅；
> - 或把 `rules/ads-cn.json` 下载到手机，用 Karing 的本地文件导入。

### 2. 让规则生效

导入后在规则集列表里启用它，动作选择 **拒绝 / Reject**（不要选「代理」，我们要的是直接掐断）。

### 3. 验证

Karing → 日志 / 连接，正常打开一集视频，观察是否有 `reject` 记录、域名是否命中列表。

## 用法二：AdGuard Home / AdGuard iOS

在「过滤器 → 自定义过滤列表」里添加：

```
https://raw.githubusercontent.com/Cpc0101/Karing/main/rules/ads-cn.txt
```

或直接把 `ads-cn.txt` 的内容粘贴成本地规则。

## 用法三：sing-box / SFA

```json
{
  "route": {
    "rule_set": [
      { "type": "remote", "tag": "ads-cn",
        "url": "https://raw.githubusercontent.com/Cpc0101/Karing/main/rules/ads-cn.json",
        "format": "source" }
    ],
    "rules": [
      { "rule_set": "ads-cn", "action": "reject" }
    ]
  }
}
```

## 误伤排查

四个 App 的风控较严，出现「广告没了但播放失败 / 无法登录 / 白屏」时：

1. 打开 Karing 日志，找到被 reject 的域名
2. 在 `ads-cn.json` 的 `domain_suffix` 里删掉对应条目（或在客户端里加白名单）
3. 重新加载配置

典型容易误伤的条目：`policy.video.iqiyi.com`（播放策略）、`api.*`（接口）、`*.hitv.com`（芒果 CDN）。

## 更新

规则来自 anti-AD 的定期快照。上游更新后，重新执行仓库根目录的生成逻辑即可（见 `rules/README.md` 同级的提交记录），或直接手动替换域名。

## 来源与许可

- 规则数据：[anti-AD](https://github.com/privacy-protection-tools/anti-AD)，MIT License
- 本规则集：随本仓库以 GPL-3.0 发布
- 仅用于个人研究，不对拦截效果作任何保证
