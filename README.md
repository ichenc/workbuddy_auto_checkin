# WorkBuddy 多账号自动签到（GitHub Actions）

每天定时给多个 WorkBuddy 账号签到领积分、派猫猫旅行，结果汇总成一张飞书卡片。

脚本幂等：已签不重领、已派不重派；单个账号失败不影响其它账号。

**账号配置推荐「一号一个 Secret」**：每个账号单独建一个 `WB_TOKEN_<账号名>`，新增/删除账号只需增删 Secret，不用改 workflow。旧的 `WB_ACCOUNTS`（一个 Secret 装 JSON）仍然兼容。

## 文件

| 文件                            | 作用                                       |
| ----------------------------- | ---------------------------------------- |
| `wb_auto.py`                  | 云端执行主体：遍历全部账号，签到 / 领奖 / 派出 / 推飞书         |
| `refresh_token.exe`           | 本机一次性导出 token（免 Python，双击即用，自动取当前登录账号） |
| `.github/workflows/daily.yml` | 定时任务（08:10 / 14:10 / 20:10 北京时间，三时段互为备份） |

> `refresh_token.exe` 为 **v2**：修复了旧版在 WorkBuddy 升级到 5.13 之后仍去读遗留旧目录
> （`%LOCALAPPDATA%\CodeBuddyExtension\Data\Public\auth`）、从而导出**上一个账号**的过期
> token 的问题。现行凭据目录 `~/.workbuddy/auth/` 已是首选来源，旧目录只在它不存在时才回退。

## 用法

### 1. 新建仓库并上传

新建 Private 仓库，把本文件夹全部文件上传，`.github`**&#x20;文件夹必须带上**（网页拖拽容易漏掉点开头的文件夹，建议 `git push`）。

上传后进 **Actions** 页签，点 **I understand my workflows, go ahead and enable them** 启用。

### 2. 逐个账号导出 token

本机装好 WorkBuddy 并登录账号 A，双击 `refresh_token.exe`（首次被 SmartScreen 拦截：**更多信息 → 仍要运行**），

复制 `----- 以下为 token -----` 到 `----- 以上为 token -----` 之间的整段字符；

退出登录换账号 B，再运行一次导出。每个账号重复一次，token 分别保存好。

> **换账号不会串号**：程序直接读 WorkBuddy 当前使用的凭据目录，退出登录、换号、重登之后
> 重新运行，拿到的就是新账号的 token。若当前处于未登录状态，它会明确提示「请先在 WorkBuddy
> 登录」，而不是拿别的账号遗留的旧凭据凑数。

运行结束后窗口里还会打印一行凭据信息，确认一下 uid 是不是你要导出的那个账号：

```text
[凭据] 文件: C:\Users\<你>\.workbuddy\auth\workbuddy-desktop.info
[凭据] 账号: 文件记录 a51ebcaf-… / 令牌签发 a51ebcaf-…
[凭据] 令牌签发时间: 2026-12-18 15:35:28（字段 accessToken）
```

两行 uid 不一致会额外提示「两者不一致！」，说明读到的并非当前登录账号。

![refresh\_token 输出](assets/refresh_token输出.jpg)

### 2.1 命令行参数（可选）

双击即用即可；在终端里运行或需要排查时用这些：

| 参数                   | 作用                                                                          |
| ---------------------- | ----------------------------------------------------------------------------- |
| `--list`               | 列出所有候选凭据文件、账号 uid、修改时间，用来确认「到底读到了哪一份」         |
| `--refresh`            | 导出 `refreshToken` 而不是 `accessToken`（有效期更长，适合长期免登录）         |
| `--gh-repo OWNER/REPO` | 装好 `gh` CLI 并 `gh auth login` 后，直接把 token 写进该仓库的 `WB_ACCESS_TOKEN` |
| `WORKBUDDY_AUTH_FILE`  | 环境变量，指定使用哪个凭据文件（一般不需要设置）                              |

```bat
refresh_token.exe --list
refresh_token.exe --refresh
```

### 3. 配置 Secret（推荐：一号一个）

仓库 → **Settings → Secrets and variables → Actions → New repository secret**：

| Name                   | 内容                                                     |
| ---------------------- | -------------------------------------------------------- |
| `WB_TOKEN_<账号名>`    | 该账号导出的 token，例如 `WB_TOKEN_主号`、`WB_TOKEN_小号A` |
| `FEISHU_WEBHOOK`       | 飞书群自定义机器人地址（建机器人时**不要勾签名校验**）      |

几号一个 Secret，几个 Secret 就几个账号；名字（`<账号名>` 部分）就是飞书卡片上的显示名。

![Secret 配置](assets/github_配置action的飞书、wb_access_token.png)

### 4. 手动跑一次验证

Actions 页签左侧选本 workflow → **Run workflow**，等十几秒，飞书收到卡片即成功。

## WB_TOKEN_\<账号名\> 填写要点

```
Secret 名：WB_TOKEN_主号    值：eyJ...=
Secret 名：WB_TOKEN_小号A   值：eyJ...=
Secret 名：WB_TOKEN_2       值：eyJ...=
```

- Secret 名必须以 `WB_TOKEN_` 开头，后面跟账号名；`WB_TOKEN_` 后面为空的会被忽略。
- **新增账号不用改 workflow**：在 Settings 里新建一个 `WB_TOKEN_<账号名>` 即可；删除账号就删掉对应 Secret。
- 账号名只用于卡片展示，顺序按名字自然排序（数字按数值：`2` 在 `10` 前面）。
- token 整段复制，别漏结尾的 `=`，中间不能有空格或换行；无效条目会被跳过并在日志里告警，不打断其它账号。
- 只要存在任意一个有效的 `WB_TOKEN_*`，就按新方式跑；旧的 `WB_ACCOUNTS` / `WB_ACCESS_TOKEN` 此时被忽略。
- 全部 `WB_TOKEN_*` 都无效时会报配置错误，不会悄悄退回旧方式。
- 只签一个账号时，也可以只建一个 `WB_TOKEN_主号`，或不建任何 `WB_TOKEN_*` 而用旧的单账号 Secret `WB_ACCESS_TOKEN`。

> 说明：GitHub Actions 不允许在表达式里按前缀枚举 Secret，所以 workflow 用 `toJSON(secrets)` 把 Secret 集合传给脚本，脚本只挑 `WB_TOKEN_` 开头的键，不会打印原始内容。这会让本 job 拿到仓库的全部 Secret，请只在自己的 Private 仓库里这么用；若介意，可改用显式列出 `WB_TOKEN_1` / `WB_TOKEN_2` / … 的写法。

## WB\_ACCOUNTS 填写要点（旧方式，兼容）

不建任何 `WB_TOKEN_*` Secret 时，脚本仍读取原来的 `WB_ACCOUNTS`：

```
{"主号":"eyJ...=","小号A":"eyJ...=","小号B":"eyJ...="}
```

- 引号、逗号、冒号都必须是**英文半角**；token 整段复制，别漏结尾的 `=`，中间不能有空格或换行。
- 名字只用于卡片展示，顺序按 JSON 里写的顺序渲染。
- **只填已经导出 token 的账号**：留空、占位符或没粘完整的条目会被自动跳过并在日志里告警，不打断其它账号；一个有效账号都没有时才报配置错误。
- 也支持对象形式 `{"主号":{"token":"...="}}` 和数组形式 `[{"name":"主号","token":"...="}]`，见 `wb_auto.py` 的 `load_accounts()` 注释。
- 只签一个账号时，可不建 `WB_ACCOUNTS`，改建单账号 Secret `WB_ACCESS_TOKEN` 也能跑。

## 注意事项

- **token 约 28 天过期**：日志或飞书出现「认证被拒 / 401 / 403」，就重跑 `refresh_token.exe`，把对应账号的 Secret `WB_TOKEN_<账号名>` 里的 token 更新掉；若希望有效期更长，可改用 `refresh_token.exe --refresh` 导出的 `refreshToken`。
- **导出前先确认账号**：`refresh_token.exe` 会打印凭据来源文件、账号 uid 与令牌签发时间。若提示「两者不一致」或 uid 不是你想要的账号，多半是本机 WorkBuddy 还没切过去——先在 WorkBuddy 里切好账号再导出。
- **账号建议 10~20 以内**：单 job 超时 20 分钟、飞书单条消息体 20 KB，再多就要拆仓库或拆卡片。
- **三个 cron 是冗余备份**：每次运行都跑全部账号，不要把账号拆到不同时段，否则某次 cron 被 GitHub 丢弃时那组账号当天会漏签。
- 平台规则通常要求一人一号，多账号使用可能触发风控，风险自行承担。
