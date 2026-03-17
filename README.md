# Ubuntu 云桌面环境下 OpenClaw 配置、调试与 Feishu 接入完整手册

## 1. 文档目的

本文档用于记录一台安装了 Ubuntu 桌面的云服务器，从基础环境识别、中文输入法配置、OpenClaw 基本使用，到 Feishu 机器人接入、Android 手机访问、代理排障、常见错误修复的完整过程。文档面向 Ubuntu 初学者，尽量用最直接、最可重复的方式描述每一步，重点覆盖已经在实际环境中验证过的有效步骤，以及本次排障过程中确认过的常见坑点。

本文档不是 OpenClaw 官方说明的简单转载，而是结合一台实际云服务器环境写出的实战记录。你可以把它理解为“从零到可用”的操作手册，也可以把它当成后续排障的索引文档。

本次环境的关键特征如下：

- 云平台：阿里云 ECS
- 操作系统：Ubuntu 22.04.5 LTS
- 桌面环境：GNOME
- 图形会话：Xorg
- 虚拟化形态：LXC
- OpenClaw 版本：2026.2.26
- 访问方式：VNC 桌面 + 终端
- 输入法需求：中文五笔
- 目标：通过 Feishu 让 Android 手机上可以给 OpenClaw 发消息，并在云桌面浏览器中继续使用 OpenClaw Dashboard

本文档强调三个原则：

1. 先确认环境，再配服务。
2. 先让主链路稳定，再处理高级特性。
3. 每遇到异常，先用日志和配置验证根因，不要盲改。

---

## 2. 当前云服务器环境画像

在开始调试 OpenClaw 之前，先要确认系统基本信息。因为很多后续行为，例如桌面快捷键、VNC 键盘传递、代理环境、systemd 用户服务、输入法框架、图形界面兼容性，都与系统环境有关。

本次环境经实际命令确认，结论如下：

- 系统版本：Ubuntu 22.04.5 LTS
- 代号：Jammy Jellyfish
- 内核：Linux 5.15.0-144-generic
- 架构：x86_64
- 云厂商：Alibaba Cloud ECS
- 虚拟化：LXC
- 桌面环境：GNOME
- 图形会话：ubuntu-xorg

对这个环境的实用理解如下：

1. Ubuntu 22.04 是稳定的长期支持版本，很多桌面工具、输入法、Node 环境、代理软件都能直接用。
2. GNOME + Xorg 组合对远程桌面、键盘快捷键、旧应用兼容性通常比 Wayland 更稳。
3. LXC 容器化环境说明这台机器并不是传统的完整裸机或完整虚拟机，因此某些驱动、底层服务、图形加速、设备访问能力可能受限，但这不影响 OpenClaw、VNC、飞书机器人这类应用层任务。
4. 如果后续遇到 systemd 或桌面行为与普通 Ubuntu 教程不一致，不要先怀疑命令错误，要先考虑云环境和容器环境差异。

---

## 3. 如何查看 Ubuntu 与桌面环境信息

建议任何新机器上来先运行以下命令：

```bash
hostnamectl
cat /etc/os-release
echo $XDG_CURRENT_DESKTOP
echo $DESKTOP_SESSION
echo $GDMSESSION
```

这些命令的用途分别是：

- `hostnamectl`：看系统版本、内核、架构、主机名、虚拟化信息。
- `cat /etc/os-release`：看发行版详情。
- `echo $XDG_CURRENT_DESKTOP`：看当前桌面环境。
- `echo $DESKTOP_SESSION`：看当前桌面会话类型。
- `echo $GDMSESSION`：进一步确认图形登录会话。

如果图形环境变量为空，还可以执行：

```bash
ps -e | grep -E 'gnome|xfce|kde|plasma|mate|cinnamon|lxqt'
```

常见判断方法：

- 如果看到 `ubuntu:GNOME`，说明是 Ubuntu 默认 GNOME 桌面。
- 如果看到 `ubuntu-xorg`，说明是 Xorg/X11 图形会话。
- 如果变量都为空，可能当前终端不是图形桌面内打开，而是通过纯 SSH 或容器终端进入。

建议把以上输出保存在自己的运维笔记里，后面任何“桌面相关异常”都能以此作为起点。

---

## 4. 安装中文五笔输入法

### 4.1 为什么先配置输入法

如果你要长期在 Ubuntu 图形环境中操作 OpenClaw、浏览日志、编辑配置、使用浏览器访问 Dashboard，那么中文输入法是基础设施，不建议拖到后面。尤其是你在 VNC 桌面里操作，如果输入法切换方案不顺手，后续会持续影响效率。

### 4.2 Ubuntu 22.04 上推荐的五笔方案

对于 Ubuntu 22.04 + GNOME，最稳的是先用系统默认的 IBus 方案，不要一开始就混装 Fcitx、Sogou 等多个输入法框架。推荐安装：

```bash
sudo apt update
sudo apt install ibus-table-wubi
```

如果还需要拼音，再安装：

```bash
sudo apt install ibus-pinyin
```

### 4.3 86 五笔怎么选

在系统输入源列表里，可能看到多个五笔项，例如：

- `Chinese (WuBiHaiFeng86)`
- `Chinese (WuBiJidian86)` 或类似名称

如果你习惯传统 86 五笔，优先选择：

```text
Chinese (WuBiHaiFeng86)
```

这个更接近大家常说的“海峰 86 五笔”习惯。

需要注意的是，这两个都不是“五笔拼音混输”。如果你想忘字时还能顺手打拼音，最简单可靠的方法是：

1. 保留 `WuBiHaiFeng86`
2. 额外添加一个拼音输入法
3. 通过快捷键在五笔和拼音之间切换

### 4.4 在 GNOME 中添加输入源

图形界面路径：

1. 打开“设置”
2. 进入“键盘”
3. 在“输入源”中点击 `+`
4. 选择 `Chinese (China)`
5. 添加 `WubiHaiFeng86`
6. 如果需要，再添加 `Pinyin`

### 4.5 VNC 环境下为什么 `Super + Space` 不好用

在 Ubuntu 中，`Super` 键通常就是 Windows 键，所以理论上 `Super + Space` 可以切换输入法。但在 VNC 场景下，这个快捷键往往会被本地 Windows 或本地远程工具截获，导致切换的是你本机输入法，而不是 VNC 里 Ubuntu 的输入法。

你已经验证过一个更稳的方法：直接点击 Ubuntu 顶栏里的输入法图标手动切换。这是初学者最省事的方式。

如果你未来想改快捷键，可以在“设置 -> 键盘”中把输入法切换键改成不容易被远程桌面截获的组合，比如：

- `Ctrl + Space`
- `Alt + Shift`

---

## 5. OpenClaw 的基本位置与常见目录

在这台机器上，实际出现过多个与 OpenClaw 有关的位置：

- `~/.openclaw`
- `~/.nvm/versions/node/v24.14.0/lib/node_modules/openclaw`
- `~/openclaw`

实际使用中需要区分：

1. `~/.openclaw`
   这是用户级配置目录，最重要。里面通常保存：
   - `openclaw.json`
   - agent 目录
   - 会话数据
   - 本地插件
   - 日志或状态文件

2. `~/.nvm/.../node_modules/openclaw`
   这是通过 npm 全局安装后的 OpenClaw 程序位置，属于程序本体。

3. `~/openclaw`
   这不一定是 npm 安装目录，可能是你单独的工作目录或别的项目目录，不能混淆成配置目录。

在排障时，优先关注以下文件：

```bash
~/.openclaw/openclaw.json
~/.openclaw/agents/main/agent/models.json
```

原因：

- `openclaw.json` 决定通道、Gateway、全局设置。
- `models.json` 很可能保存当前 agent 实际使用的模型认证信息。

很多人以为只改一个地方就够了，实际上运行时经常从 agent 目录里的模型配置取值，这一点在后续 `401 Jwt is missing` 排障里非常关键。

---

## 6. 如何确认 OpenClaw 已安装且能用

推荐按顺序执行：

```bash
which openclaw
openclaw --version
openclaw status
openclaw channels status
openclaw gateway status
```

这些命令的作用如下：

- `which openclaw`：确认命令是否在 PATH 中。
- `openclaw --version`：确认版本。
- `openclaw status`：看整体状态。
- `openclaw channels status`：看各聊天通道状态。
- `openclaw gateway status`：看 Gateway 服务状态。

本次环境实际版本为：

```text
2026.2.26
```

如果你能看到版本号，说明程序至少已经可执行。

---

## 7. Dashboard 与 Gateway 的基本关系

OpenClaw 在浏览器中的控制台一般通过 Gateway 提供服务。常见访问方法有两种：

1. 直接用命令打开：

```bash
openclaw dashboard
```

2. 手动打开本地地址：

```text
http://127.0.0.1:18789/
```

本次环境里，Gateway 配置端口是：

```json
"gateway": {
  "port": 18789
}
```

建议优先用：

```bash
openclaw dashboard
```

因为它会自动构造带认证 token 的地址，例如：

```text
http://127.0.0.1:18789/#token=...
```

这比你手工输入裸地址更稳。

如果 Dashboard 已经能打开，但聊天时报认证错误，不要先怀疑网页坏了，要分清楚到底是：

1. 网页与 Gateway 之间的认证失败
2. OpenClaw 与上游模型之间的认证失败

这两个问题现象相似，但根因不同。

---

## 8. `401 Jwt is missing` 的根因与修复

### 8.1 问题现象

浏览器里 Dashboard 能打开，但发送消息时失败，日志中出现：

```text
401 Jwt is missing
```

### 8.2 本次问题的真实根因

本次故障不是 Dashboard 本身坏了，也不是 Feishu 出问题，而是配置文件里曾被错误替换成占位符，例如：

```text
__KEEP_YOUR_EXISTING_GATEWAY_API_KEY__
__KEEP_YOUR_EXISTING_GATEWAY_AUTH_TOKEN__
```

后来虽然 `openclaw config get` 显示的是：

```text
__OPENCLAW_REDACTED__
```

但这只能说明“有值”，不能说明“这个值有效”。通过 `openclaw models status --probe` 的输出可以定位，运行时实际使用的是错误占位符，而不是正确的 JWT。

### 8.3 如何排查

先看默认模型：

```bash
openclaw config get agents.defaults.model.primary
```

再看 provider 配置：

```bash
openclaw config get models.providers.gateway.apiKey
openclaw config get models.providers.bailian.apiKey
```

再进一步用探针命令验证：

```bash
openclaw models status --probe
```

如果日志中出现 `401 Jwt is missing`，同时显示实际源来自：

```text
~/.openclaw/agents/main/agent/models.json
```

那么要重点检查这个文件。

### 8.4 修复方法

先搜索占位符：

```bash
grep -R "__KEEP_YOUR_EXISTING_GATEWAY_API_KEY__\|__KEEP_YOUR_EXISTING_GATEWAY_AUTH_TOKEN__" ~/.openclaw -n
```

然后把以下文件中的占位符换回真实值：

- `~/.openclaw/openclaw.json`
- `~/.openclaw/agents/main/agent/models.json`

修改完后重启 Gateway：

```bash
openclaw gateway stop
openclaw gateway start
```

再执行：

```bash
openclaw models status --probe --probe-provider gateway
```

如果不再出现 `401 Jwt is missing`，说明已经修复。

### 8.5 这一类错误的经验总结

1. `__OPENCLAW_REDACTED__` 不代表值有效。
2. Dashboard 能打开不代表模型认证没问题。
3. 如果只是聊天时报 JWT 错误，优先看 provider API key，而不是网页认证。
4. 修改配置后一定要重启 Gateway。

---

## 9. `openim` 旧配置冲突问题

### 9.1 问题现象

执行 `openclaw status` 或 `openclaw channels add` 时出现：

```text
channels.openim: unknown channel id: openim
plugins.entries.openim: plugin not found: openim
```

### 9.2 根因

说明以前的配置里残留了 `openim` 这个通道和插件记录，但当前 OpenClaw 版本里已经没有对应的 channel 或插件可用，因此配置被判定为无效。

### 9.3 修复方案

优先执行：

```bash
openclaw doctor --fix
```

如果自动修复不彻底，再手工编辑 `~/.openclaw/openclaw.json`，删除：

- `channels.openim`
- `plugins.entries.openim`
- `plugins.installs.openim`

### 9.4 是否还要保留 `openim`

在本次环境中，`openim` 更像是某种旧的、定制的、非当前官方标准通道。因为当前版本已经明确报错不识别该 channel。对于“浏览器 Dashboard + Feishu 手机接入”这个目标，没有必要依赖 `openim`。

所以更稳的路线是：

- 浏览器端继续用 OpenClaw 自带 Dashboard
- 手机端使用 Feishu channel

不要把 `openim` 当成必需组件。

---

## 10. Feishu 插件冲突与正确处理方式

### 10.1 问题现象

执行 `openclaw channels add` 时，出现类似：

```text
duplicate plugin id detected
Cannot find module .../dist/plugin-sdk/index.js/feishu
```

### 10.2 根因

本次环境中同时存在两个 Feishu 插件来源：

1. OpenClaw 自带的内置插件 `stock:feishu`
2. 手工安装到 `~/.openclaw/extensions/feishu` 的全局插件

当两个插件 ID 相同且版本不兼容时，全局插件会抢先被加载，导致内置插件被遮住，最终报模块找不到或版本不匹配。

### 10.3 正确做法

不要继续折腾额外下载的全局 Feishu 插件，优先使用当前 OpenClaw 自带的 Feishu 插件。

处理方法：

```bash
mkdir -p ~/.openclaw/extensions-disabled
mv ~/.openclaw/extensions/feishu ~/.openclaw/extensions-disabled/feishu-broken-backup
openclaw plugins enable feishu
openclaw gateway restart
openclaw plugins list
```

确认点：

- 不再出现 duplicate warning
- Feishu 插件来源为 `stock:feishu/index.ts`

### 10.4 经验总结

如果 OpenClaw 版本本身已经内置某个 channel 插件，不要轻易再安装一个外部同名插件。否则很容易造成版本遮蔽和加载冲突。

---

## 11. 正确接入 Feishu 机器人

### 11.1 为什么 Feishu 适合本环境

本次环境是云服务器 + Ubuntu 桌面 + VNC，并且已经存在代理配置。Feishu 在 OpenClaw 中支持 WebSocket 长连接模式，这意味着：

- 不需要自己暴露公网 Webhook 地址
- 不需要额外的 tunnel 才能收消息
- 只要 OpenClaw 能主动连到飞书即可

这非常适合没有固定公网回调条件的云桌面环境。

### 11.2 在飞书开放平台的准备工作

你需要在 `open.feishu.cn` 创建企业自建应用，并完成以下操作：

1. 创建应用
2. 记录 `App ID`
3. 记录 `App Secret`
4. 开启 Bot 能力
5. 配置权限
6. 发布应用

本次实际连通时，最核心的凭证是：

- `App ID`
- `App Secret`

### 11.3 用 OpenClaw 添加 Feishu channel

命令：

```bash
openclaw channels add
```

在向导中：

1. 选择 `Feishu/Lark`
2. 输入 `App ID`
3. 输入 `App Secret`
4. 选择 `Feishu (feishu.cn) - China`
5. 设置群聊策略

你在实际操作中已经验证过以下现象：

```text
Feishu connection test
Connected as ...
```

这说明 OpenClaw 已经能成功用你提供的凭证连接飞书。

### 11.4 如何判断是否真正配置成功

执行：

```bash
openclaw channels status
```

如果看到：

```text
Gateway reachable.
- Feishu main: enabled, configured, running
```

就说明 Feishu 通道已经启动并处于运行状态。

注意，连接测试成功不等于配置已正确落盘。你前面就遇到过“连接成功但 `channels.feishu` 路径不存在”的情况，这说明向导可能没有最终把配置写入。遇到这种情况，应使用：

```bash
openclaw channels status
openclaw config get channels.feishu
```

联合确认。

---

## 12. Feishu 配置结构的正确理解

这是本次排障里非常重要的一章。

### 12.1 错误配置示例

你曾经出现过这样的结构：

```json
{
  "accounts": {
    "main": {
      "appId": "...",
      "appSecret": "...",
      "botName": "seanClaw"
    },
    "default": {
      "dmPolicy": "pairing",
      "groupPolicy": "open"
    }
  }
}
```

这个结构的问题是：

- `main` 里有账号凭证
- `default` 却不是账号，而是策略字段

结果就是在一些需要“默认账号”发消息的场景，例如配对通知时，OpenClaw 会报：

```text
Feishu account "default" not configured
```

### 12.2 正确思路

应该把：

- `appId` / `appSecret` / `botName` 放到 `accounts.<accountId>`
- `dmPolicy` / `groupPolicy` 放到 `channels.feishu` 顶层
- 用 `defaultAccount` 指定默认出站账号

建议结构如下：

```json
{
  "enabled": true,
  "domain": "feishu",
  "connectionMode": "websocket",
  "defaultAccount": "main",
  "dmPolicy": "pairing",
  "groupPolicy": "open",
  "accounts": {
    "main": {
      "appId": "你的 App ID",
      "appSecret": "你的 App Secret",
      "botName": "seanClaw"
    }
  },
  "groups": {
    "*": {
      "requireMention": true
    }
  }
}
```

### 12.3 调整命令

可以尝试：

```bash
openclaw config set channels.feishu.defaultAccount main
openclaw config set channels.feishu.dmPolicy pairing
openclaw config set channels.feishu.groupPolicy open
openclaw config unset channels.feishu.accounts.default
openclaw gateway restart
```

如果当前版本的 `config` 子命令对复杂对象支持不理想，则直接编辑 `~/.openclaw/openclaw.json` 更可靠。

---

## 13. Android 手机上使用 Feishu 与 OpenClaw 配对

### 13.1 配对模式的作用

为了避免任何人直接私聊你的机器人并拿到控制权限，可以把私聊策略设置为：

```json
"dmPolicy": "pairing"
```

这样别人第一次私聊机器人时，OpenClaw 会要求配对。

### 13.2 实际配对流程

1. 在 Android 飞书里找到机器人
2. 私聊机器人
3. 机器人返回一个配对码
4. 在云服务器终端执行：

```bash
openclaw pairing list feishu
```

5. 找到待审批项后批准：

```bash
openclaw pairing approve feishu <配对码> --notify
```

### 13.3 为什么会出现“批准成功但通知失败”

你已经遇到过这个现象：

```text
Approved feishu sender ...
Failed to notify requester: Error: Feishu account "default" not configured
```

这并不表示配对失败，而是表示：

- 配对记录已经批准成功
- 只是自动回通知消息时，默认账号配置不对

配对成功与否，以 `Approved feishu sender ...` 为准。

### 13.4 如何验证配对是否生效

批准后，直接回到手机飞书里，继续给机器人发：

```text
hi
```

或者：

```text
/status
```

如果能正常收到回复，就说明私聊链路已经打通。

---

## 14. 群聊策略与共享给其他人使用

### 14.1 如果只自己用

私聊最合适：

```json
"dmPolicy": "pairing"
```

### 14.2 如果想给同一个飞书租户的其他人使用

有两条思路：

1. 私聊共享  
   每个人首次私聊时都走配对，管理员逐一批准。

2. 群聊共享  
   把机器人拉进群，让大家在群里 `@机器人` 使用。

### 14.3 群聊开放但要求 `@`

这是本次环境里最稳、最不容易打扰群的配置：

```json
"groupPolicy": "open",
"groups": {
  "*": {
    "requireMention": true
  }
}
```

含义：

- 所有群都允许响应
- 但必须明确 `@机器人` 才会回复

### 14.4 群白名单模式

如果只想让特定几个群能用，可以配置：

```json
"groupPolicy": "allowlist",
"groupAllowFrom": [
  "oc_xxx",
  "oc_yyy"
]
```

### 14.5 群白名单填错了怎么办

可以直接用 `config set` 改，或者手工编辑 `openclaw.json`。

例如：

```bash
openclaw config set channels.feishu.groupAllowFrom '["oc_xxx"]' --strict-json
openclaw gateway restart
```

如果当前配置没有正确落盘或层级不对，手工编辑反而更直观。

---

## 15. 代理、Clash Meta 与 Feishu 直连问题

### 15.1 为什么会怀疑代理

你的 shell 为了访问 Google 配置了代理环境变量，并使用 Clash Meta。之后在 Feishu 调试过程中出现了以下现象：

- 调用 `https://open.feishu.cn/open-apis/bot/v3/info` 返回 `502 Bad Gateway`
- 日志中底层 host 显示为 `127.0.0.1`

这说明请求实际上先被发给本地代理，再由代理去访问飞书。

### 15.2 如何确认确实走了代理

对比两条命令：

```bash
curl -I --noproxy open.feishu.cn https://open.feishu.cn
curl -I https://open.feishu.cn
```

在本次环境中：

- 直连返回 `HTTP/2 404`
- 走代理时会先出现 `HTTP/1.1 200 Connection established`

这里的 `404` 并不表示直连失败，因为访问的是根路径 `/`，不是实际 API 路径。关键在于“直连请求能成功到达飞书”，而不是状态码必须是 200。

### 15.3 为什么推荐 Feishu 直连

Feishu 属于你当前业务主链路的一部分。如果所有聊天收发都先经过本地代理，再由代理转发，那么代理异常、国外节点、规则误判、透明代理拦截都可能导致：

- 连接不稳定
- 502 Bad Gateway
- token 失效误判
- WebSocket 行为异常

因此最佳实践是：

- Google 等受限外网走代理
- Feishu 相关域名走直连

### 15.4 建议的环境变量

当前 shell 可先加：

```bash
export NO_PROXY="127.0.0.1,localhost,.feishu.cn,open.feishu.cn"
export no_proxy="$NO_PROXY"
```

如果未来使用国际版 Lark，再加：

```bash
export NO_PROXY="127.0.0.1,localhost,.feishu.cn,open.feishu.cn,.larksuite.com,open.larksuite.com"
export no_proxy="$NO_PROXY"
```

### 15.5 如果 Gateway 作为 systemd 用户服务运行

仅在当前 shell 里设置 `NO_PROXY` 可能对后台服务无效。这时需要给用户服务加环境变量：

```bash
systemctl --user edit openclaw-gateway.service
```

写入：

```ini
[Service]
Environment="NO_PROXY=127.0.0.1,localhost,.feishu.cn,open.feishu.cn"
Environment="no_proxy=127.0.0.1,localhost,.feishu.cn,open.feishu.cn"
UnsetEnvironment=HTTP_PROXY HTTPS_PROXY http_proxy https_proxy ALL_PROXY all_proxy
```

然后执行：

```bash
systemctl --user daemon-reload
systemctl --user restart openclaw-gateway.service
```

### 15.6 Clash Meta 规则建议

如果你开启了 TUN 或透明代理，仅靠 `NO_PROXY` 仍可能不够。建议在 Clash Meta 规则中增加：

```text
DOMAIN,open.feishu.cn,DIRECT
DOMAIN-SUFFIX,feishu.cn,DIRECT
```

国际版再加：

```text
DOMAIN,open.larksuite.com,DIRECT
DOMAIN-SUFFIX,larksuite.com,DIRECT
```

---

## 16. Feishu 卡片流式回复权限问题

### 16.1 问题现象

日志中出现：

```text
Create card failed: Access denied. One of the following scopes is required: [cardkit:card:write]
```

### 16.2 根因

OpenClaw 在 Feishu 中尝试用“卡片流式回复”的方式展示回答，但你的飞书应用尚未开通：

```text
cardkit:card:write
```

这时流式卡片创建失败。

### 16.3 是否代表机器人完全不可用

不一定。你后面日志里还有：

```text
dispatch complete (queuedFinal=true, replies=1)
```

这说明尽管流式卡片失败，OpenClaw 仍有机会回退成普通消息发送。也就是说，主链路未必完全断掉。

### 16.4 正式修复方案

去飞书开放平台为应用申请并开通：

- `cardkit:card:write`
- 视情况确认 `cardkit:card:read`

完成后重新发布应用，并重启 Gateway。

### 16.5 临时规避方案

如果你先想追求稳定，而不是追求流式卡片效果，可以尝试关闭 Feishu 流式输出，让回答完整生成后再发送。不同版本的配置项可能有差异，但总体思路是不使用需要 CardKit 写权限的实时卡片渲染模式。

如果版本命令支持，可尝试：

```bash
openclaw config set channels.feishu.streaming false
openclaw gateway restart
```

如果当前版本文档和实现不一致，优先查日志与实际行为。

---

## 17. 为什么说 Feishu 不需要 tunnel

这是本次调试里一个常见误区。

很多人做机器人接入时，第一反应是需要：

- 公网域名
- HTTPS 回调地址
- 反向代理
- tunnel

但在 OpenClaw 的 Feishu channel 场景里，使用的是 WebSocket 长连接思路。即：

- OpenClaw 主动发起连接
- 飞书通过这个持久连接推送事件

因此对你这台云服务器来说，重点不是“把服务暴露到公网”，而是：

1. OpenClaw 到飞书的主动连接必须正常
2. 代理不要干扰飞书域名
3. 凭证正确
4. 权限足够

所以如果 Feishu 接入失败，不要先去折腾 tunnel。先看：

- 凭证
- 插件冲突
- 配置结构
- 权限
- 代理

---

## 18. 一套推荐的最终配置思路

对于当前环境，建议的目标配置逻辑如下：

1. 浏览器使用 OpenClaw 自带 Dashboard
2. Android 手机使用 Feishu 私聊机器人
3. 群聊可用，但默认要求 `@机器人`
4. Google 等外网流量走 Clash
5. Feishu 相关域名直连
6. 不再使用过期的 `openim`
7. 不再安装额外的全局 Feishu 插件，使用内置插件

示意配置可以类似：

```json
{
  "channels": {
    "feishu": {
      "enabled": true,
      "domain": "feishu",
      "connectionMode": "websocket",
      "defaultAccount": "main",
      "dmPolicy": "pairing",
      "groupPolicy": "open",
      "accounts": {
        "main": {
          "appId": "你的 App ID",
          "appSecret": "你的 App Secret",
          "botName": "seanClaw"
        }
      },
      "groups": {
        "*": {
          "requireMention": true
        }
      }
    }
  }
}
```

这份示意只表达结构，不建议直接覆盖你的完整配置文件。修改时应保留你现有的：

- `models`
- `gateway`
- `agents`
- `tools`

等其它已经工作的部分。

---

## 19. 建议长期保留的排障命令

以下命令建议记住，后续任何异常都优先从这里开始：

### 19.1 基本状态

```bash
openclaw --version
openclaw status
openclaw gateway status
openclaw channels status
openclaw channels status --deep
```

### 19.2 配置查看

```bash
openclaw config get channels.feishu
openclaw config get agents.defaults.model.primary
openclaw config get models.providers.gateway.apiKey
```

### 19.3 模型探针

```bash
openclaw models status --probe
openclaw models status --probe --probe-provider gateway
openclaw models status --probe --probe-provider bailian
```

### 19.4 配对管理

```bash
openclaw pairing list feishu
openclaw pairing approve feishu <CODE> --notify
```

### 19.5 日志观察

```bash
openclaw logs --follow
```

### 19.6 代理环境确认

```bash
env | grep -i proxy
curl -I --noproxy open.feishu.cn https://open.feishu.cn
curl -I https://open.feishu.cn
```

---

## 20. 安全建议

本次调试过程中出现过以下高风险行为：

- 直接在终端或会话中贴出了 `App Secret`
- 贴出了 Gateway token
- 贴出了模型 API key/JWT

这些都属于敏感凭证，一旦泄露，别人可能直接接入你的飞书应用、访问你的 OpenClaw Gateway、或者冒用你的模型 provider 身份。

建议立即执行以下动作：

1. 在飞书开放平台轮换 `App Secret`
2. 重新生成 Gateway token
3. 如 provider JWT 曾暴露，也要同步轮换
4. 以后在复制配置时只贴脱敏版本
5. 对 `~/.openclaw/openclaw.json` 和 `~/.openclaw/agents/main/agent/models.json` 做最小权限控制

如果需要查看配置，优先用：

```bash
openclaw config get ...
```

而不是直接把完整 JSON 内容公开贴出去。

---

## 21. 从零到可用的推荐操作顺序

如果以后你要在另一台 Ubuntu 云桌面上重新搭建一遍，建议按以下顺序：

1. 查看系统与桌面环境信息
2. 配好中文输入法，确保 VNC 中能稳定输入中文
3. 确认 `openclaw --version`
4. 确认 `openclaw dashboard` 和 Gateway 基本可用
5. 清理无效的旧插件与旧 channel，例如 `openim`
6. 确认默认模型 provider 能通过 `models status --probe`
7. 使用 OpenClaw 内置 Feishu 插件，不要混装外部同名插件
8. 在飞书开放平台创建自建应用并配置权限
9. 添加 Feishu channel
10. 用 `openclaw channels status` 验证通道运行状态
11. 用 Android 飞书做私聊配对
12. 如需群聊，再配置 `groupPolicy`
13. 如果使用 Clash 代理，为 Feishu 配置直连
14. 如果要用流式卡片，再补充 `cardkit:card:write`
15. 最后整理一份稳定可复用的配置备份

这个顺序的核心思想是：每一步都只解决一个层级的问题，避免多个问题叠加后难以判断根因。

---

## 22. 最后的经验总结

这次调试最有价值的经验，不在于记住某一条具体命令，而在于形成一套判断顺序：

1. 先看环境是不是你以为的那个环境。
2. 先确定当前错误属于哪一层：系统、OpenClaw、模型 provider、Feishu、代理、权限。
3. 遇到配置问题，优先看真实运行时读取的是哪个文件。
4. 遇到插件问题，优先检查是否存在“内置插件 + 外部同名插件”冲突。
5. 遇到网络问题，先确认是否走了本地代理。
6. 遇到权限报错，先按日志缺什么补什么，不要猜。

用一句话概括本次环境下的最佳实践：

在 Ubuntu 22.04 云桌面里，使用 OpenClaw 自带 Dashboard 作为网页入口，使用内置 Feishu 插件接入手机消息，保持 Feishu 直连、Google 走代理，清理旧 `openim` 残留，避免外部同名插件覆盖内置插件，再按日志逐层修复凭证和权限问题。

如果后续你继续扩展这套环境，例如接入更多聊天平台、开放给更多同事使用、配置 systemd 自启动、增加模型 provider、启用长期记忆、绑定群白名单、或做更细的权限控制，都建议在本文档基础上继续追加章节，而不是另起一份零散笔记。

这样你未来回看时，才能始终知道一件事：哪条路径是实际验证通过的，哪条路径曾经失败过，以及为什么失败。
