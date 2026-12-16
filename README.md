# 顺丰同城急送 Skill

面向 AI 智能体的同城即时配送技能包。用户用自然语言表达寄件需求，智能体按本包的 `SKILL.md` 完成**询价 → 下单 → 支付 → 查单 → 取消**全流程。

- **技能主体**：`SKILL.md`（给模型看的业务手册、安全红线与话术规范）
- **执行入口**：`scripts/clite.js`（Node 单文件 CLI，零第三方依赖）
- **开箱即用**：连接信息随包内置，无需 MCP 连接器或额外配置；首次使用在浏览器完成一次账号授权

## 能做什么

| 能力 | 说明 |
| --- | --- |
| 授权登录 | 浏览器 OAuth 授权，凭证保存在本机，后续动作自动携带 |
| 地址解析 | 地址文本 → 城市 / 街道 / 楼宇 / 经纬度，返回可直接询价的收寄件人对象 |
| 物品选项 | 查询支持的物品类型与重量规则 |
| 询价 | 返回价格、距离、预计时效，**不产生订单**；报价约 10 分钟有效 |
| 下单 | 基于**有效期内的报价凭证**发单，客户端不可指定价格 |
| 支付 | 生成微信 / 支付宝支付参数（下单与支付分离） |
| 查单 | 订单状态、支付状态、费用、收寄件摘要 |
| 取消 | 先查询是否产生取消费，用户确认后再取消 |
| 订单记录 | 查看本机所有发单记录 |

## 适用场景

用户提到或表达以下意图时触发：

- 「同城急送」「顺丰同城」「同城快递」「同城配送」
- 「寄文件」「寄钥匙」「寄证件」「寄东西」「送东西」「跑腿」
- 「帮我取快递」「帮买」「从 A 寄到 B」「寄个东西多少钱」「多久能到」
- 「下单」「查单」「查订单」「我的订单到哪了」「订单状态」
- 「取消订单」「取消这个单」「付款」「支付链接」

## 仓库结构

```
.
├── SKILL.md            # 技能手册：服务边界、安全红线、标准动作、异常处理
├── scripts/clite.js    # 执行脚本：login / addr / quote / place / pay / show / cancel ...
├── dsh/index.mjs       # DeepSeek Harness 插件入口（自动注册本技能）
├── cordis.patch.yml    # dsh 组合包补丁
├── locale/             # 中英文技能描述
├── icon.svg            # 技能图标
└── package.json        # 包信息与 dsh bundle 声明
```

## 快速开始

### 环境要求

- Node.js ≥ 16（脚本仅使用 Node 内置模块，无需 `npm install`）
- 首次使用需要浏览器完成一次顺丰账号授权

### 安装为 AI 技能

**Claude Code / 其他支持 skills 的客户端**：把本目录放到客户端的 skills 目录下，例如：

```bash
# 用户级（所有项目可用）
cp -R sf-intra-city-skill ~/.claude/skills/

# 或项目级
cp -R sf-intra-city-skill <项目>/.claude/skills/
```

重启客户端会话后，即可通过自然语言使用「顺丰同城急送」技能。

**DeepSeek Harness（dsh）**：包内已声明 dsh bundle，由 dsh 插件管理器安装后自动注册技能，无需手动拷贝。dsh 默认沙箱可能拦截写入 `~/.sf-intra-city-skill`，此时可用 `SFTC_DATA_DIR=<工作区路径>` 指定数据目录。

### 首次授权

```bash
node scripts/clite.js whoami    # 检查授权状态
node scripts/clite.js login     # 未授权时执行，浏览器完成登录授权
```

无浏览器 / 远程环境：

```bash
node scripts/clite.js login --print-url                          # 只拿授权链接
node scripts/clite.js login --redirect-url "<登录后的完整回调URL>"  # 收尾
```

授权凭证保存在本机（macOS 钥匙串；其他平台为权限 0600 的本地文件），换机器需重新授权一次。

## 典型流程

### 1. 地址解析

```bash
node scripts/clite.js addr --side sender   --keyword "北京市朝阳区望京SOHO"
node scripts/clite.js addr --side receiver --keyword "北京市海淀区安宁庄东路7号"
```

地址匹配到多个候选时，列出候选让用户选择；选定后把候选里的 `contact` 原样用于询价。城市与坐标必须一致，否则可能被误判为「发货地址暂未开放」。

### 2. 询价

```bash
node scripts/clite.js quote \
  --from-addr-json '<寄件方 contact>' \
  --to-addr-json   '<收件方 contact>' \
  --product-type 12 --product-name "商务文件" --product-weight 1
```

- 重量单位是**千克（整数，上限 50kg）**，「不到一公斤」传 `1`，不要传 `1000`
- 报价约 10 分钟有效，过期需重新询价并再次确认
- 询价**不产生订单**

### 3. 下单与支付

**前置：用户已确认地址与费用**（智能体必须先把收寄件方、物品、重量、价格完整展示给用户）。

```bash
node scripts/clite.js place --preview-file <quote 返回的报价文件路径> --yes
node scripts/clite.js pay   --order-id <订单号> --method WX    # 或 ALI
```

- 价格由报价结果决定，**禁止客户端指定价格**
- `pay` 返回的是待拉起支付的参数，**不代表已支付**；支付状态以查单结果为准
- 下单成功后需在 15 分钟内完成支付，超时订单自动取消

### 4. 查单与取消

```bash
node scripts/clite.js show    --order-id <订单号>                 # 订单状态与费用
node scripts/clite.js reasons --order-id <订单号>                 # 取消费用与可选原因
node scripts/clite.js cancel  --order-id <订单号>                 # 先查扣费
node scripts/clite.js cancel  --order-id <订单号> --yes           # 用户确认后执行
```

- 查单不包含骑士位置与联系方式，需引导用户到顺丰同城 App / 官方小程序查看
- 取消必须先查询扣费并告知用户，取得明确同意后才带 `--yes` 执行
- 不属于当前登录用户的订单不可操作

## 命令参考

| 命令 | 说明 |
| --- | --- |
| `tools` | 查看服务端当前支持的能力 |
| `login` / `whoami` / `logout` | 授权、检查授权、清除登录态 |
| `addr --side sender\|receiver --keyword "<地址>"` | 地址解析 |
| `options` | 物品类型与重量规则 |
| `quote ...` | 询价（不产生订单） |
| `place --preview-file <报价文件> --yes` | 确认发单 |
| `pay --order-id <订单号> --method WX\|ALI` | 获取支付参数 |
| `show --order-id <订单号>` | 查询订单 |
| `reasons --order-id <订单号>` | 查询取消费用与原因 |
| `cancel --order-id <订单号> [--yes]` | 取消订单（两步确认） |
| `orders` | 本机发单记录 |
| `config` | 查看当前连接环境 |
| `raw --tool <名称> --args '<JSON>'` | 逃生舱，仅在确认参数含义后使用 |

## 安全约束

技能内置以下强制约束，智能体不得绕过：

1. **下单前必须由用户确认地址与费用**，未确认只报价、不下单
2. **取消前必须先查询扣费**，把金额与规则告知用户并取得同意
3. **价格不可协商/指定**，必须以询价凭证为准
4. **支付提示**：下单后告知 15 分钟内完成支付
5. **不承诺配送追踪**，骑士位置与联系方式引导至官方 App
6. **不向用户索要 Token、验证码或登录凭证**，授权只走浏览器 `login`
7. **同一笔订单只发一次**，结果不确定时先查单，不重试发单
8. 不向用户展示原始 JSON、字段名、错误码、服务地址等内部信息

完整规则与话术见 [`SKILL.md`](./SKILL.md)。

## 错误与退出码

脚本的 stdout 为单行 JSON，错误信息输出到 stderr，并用退出码区分类型：

| 退出码 | 含义 |
| --- | --- |
| `0` | 成功 |
| `1` | 服务端或网络错误 |
| `2` | 参数问题，或需要用户确认 |
| `3` | 未登录 / 无权限 |

常见错误码：`[AUTH_REQUIRED]`（需重新授权）、`[CONFIRM_REQUIRED]`（需用户确认）、`[FEE_CONFIRM_REQUIRED]`（取消会产生扣费）、`[ESTIMATE_INVALID]`（报价过期，需重新询价）、`[CONFIRMATION_UNKNOWN]`（发单结果未知，先查单）、`[FORBIDDEN]`（订单不属于当前用户）。完整列表见 `SKILL.md` 第 6 节。

## 数据与凭据

| 内容 | 位置 |
| --- | --- |
| 登录态（macOS） | 系统钥匙串，service `clite-mcp-session` |
| 登录态（Linux / Windows） | `~/.sf-intra-city-skill/session.json`（0600） |
| 订单索引 | `~/.sf-intra-city-skill/orders.json` |
| 报价凭证 | `~/.sf-intra-city-skill/quote-latest.json` |

CI / 容器环境可通过环境变量注入会话，只影响当前进程，不写回本机：

| 变量 | 内容 |
| --- | --- |
| `CLITE_SESSION` | 完整会话 JSON（含 `refresh_token`，支持自动续期） |
| `CLITE_TOKEN` | 仅 access token |

> `CLITE_SESSION` 含 refresh token，请通过 CI secret 注入，禁止打印到日志。

## 开发

无构建步骤，核心逻辑集中在 `scripts/clite.js`，仅使用 Node.js 内置模块：

```bash
node scripts/clite.js --help
node scripts/clite.js tools
```

## License

Proprietary
