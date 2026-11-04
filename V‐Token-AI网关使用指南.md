## 先看这里

| 项目 | 填写内容 |
| --- | --- |
| 站点 / 控制台 | `https://platform.spaceavid.com:50443` |
| CC Switch 的 API 基础地址 | `https://platform.spaceavid.com:50443/v1` |
| API Key | 在控制台“令牌 / API Keys”中创建的**个人令牌** |
| 模型名 | 以控制台“模型广场”或令牌可见模型为准 |

不要把 API Key、配置链接、导出的 CC Switch 数据库备份或截图中的完整地址发给他人。配置链接可能包含可直接使用的令牌；将它视作密码。

**自己个人梯子需要设置站点后缀域名（spaceavid.com）不走代理直接国内直连：**
<img width="800" height="500" alt="企业微信截图_17937705247370" src="https://github.com/user-attachments/assets/bf63afda-05d5-467c-988a-78e5db0d6990" />
<img width="800" height="550" alt="企业微信截图_17937704883504" src="https://github.com/user-attachments/assets/320740c4-6114-4950-a5a8-49b5693e1f70" />


## 1. 获取自己的 API Key

1. 打开 [V-Token 控制台](https://platform.spaceavid.com:50443)，注册或登录账号。
2. 进入“控制台”，找到“令牌 / API Keys”。
3. 新建一个令牌。建议名称能反映用途，例如 `cc-switch-个人电脑`。
4. 设置适当的额度、过期时间和模型权限，然后复制令牌。
5. 将令牌存入密码管理器；任何地方展示时都只保留前后少量字符，例如 `sk-****9X`。

建议每个设备或每个应用单独使用一个令牌。需要撤销某台设备时，只需删除对应令牌，不会影响其他应用。

## 2. 使用“配置链接”一键导入 CC Switch

当控制台在令牌详情页显示“配置链接”或“一键配置 CC Switch”时，优先采用此方法：

1. 先安装并启动 CC Switch。
2. 在本站控制台打开目标令牌的配置链接，选择 **CC Switch**。
3. 浏览器询问是否打开 CC Switch 时，确认打开。
4. CC Switch 会显示待导入的供应商配置。核对名称、域名是 `platform.spaceavid.com:50443`，再确认导入。
5. 在 CC Switch 中启用刚导入的供应商，并在目标应用中进行一次简单对话测试。

配置链接只适用于生成它的那一个令牌；不要转发、粘贴到公开聊天记录或提交到 Git 仓库。若误发，请立即到控制台删除该令牌并重新生成。

如果浏览器没有唤起 CC Switch，请使用下一节的手动配置。多数情况下是 CC Switch 未安装、未启动，或系统未关联 `ccswitch://` 协议。

## 3. CC Switch 手动配置

CC Switch 的官方文档将供应商分为“应用专属供应商”和“统一供应商”。只给一个应用使用时选前者；希望 Claude Code、Codex、Gemini 共用同一令牌时选后者。

CC Switch：当前 V-Token 配置页
<img width="1123" height="741" alt="image" src="https://github.com/user-attachments/assets/6927ab4a-deec-43a3-8e4a-689c905c94ba" />


图 1：CC Switch 的 V-Token 配置页示例，官网链接与 API Key 已做马赛克。截图来自本机部署环境；团队成员配置时，请将截图中的本机请求地址替换为 `https://platform.spaceavid.com:50443/v1`。

### 3.1 通用步骤

1. 在 CC Switch 选择要配置的应用，点击右上角 **+**。
2. 选择“应用专属供应商”；或切换到“统一供应商”并选择需要同步的应用。
3. 如果预设中没有本站，选择 **自定义**。对于 OpenCode / OpenClaw 可选择 **OpenAI Compatible**。
4. 填入 API Key、基础地址与模型；保存后启用供应商。
5. 需要同步多应用时，在统一供应商卡片上使用“保存并同步”或“同步”。同步会覆盖关联应用的对应配置。

### 3.2 Codex 配置

在 CC Switch 的 Codex 供应商中，使用以下值（模型名请以本站模型广场实际可用名称替换）：

| 字段 | 值 |
| --- | --- |
| 名称 | `V-Token`（可自定义） |
| API Key | 你的本站个人令牌 |
| Base URL | `https://platform.spaceavid.com:50443/v1` |
| Model | 例如控制台显示的可用模型 ID |
| Wire API | `responses` |
| Requires OpenAI Auth | 开启 |

CC Switch 写入的核心结构等价于下面的配置。示例中的令牌是占位符，不能直接使用：

```toml
# ~/.codex/config.toml
model_provider = "v_token"
model = "在这里填入控制台可用的模型 ID"
model_reasoning_effort = "high"
disable_response_storage = true

[model_providers.v_token]
name = "V-Token"
base_url = "https://platform.spaceavid.com:50443/v1"
wire_api = "responses"
requires_openai_auth = true
```

```json
// ~/.codex/auth.json
{
  "OPENAI_API_KEY": "在这里填入你的 V-Token 个人令牌"
}
```

不要手工复制上述配置覆盖已有的 `auth.json`；通过 CC Switch 添加供应商会更安全，也方便后续切换。

团队成员统一使用上述 `base_url`。不要填写图中已打码的“官网链接”字段来替代 API 请求地址：它仅用于供应商卡片跳转。

### 3.3 Claude Code / Claude Desktop 配置

1. 在 CC Switch 切换至 Claude Code 或 Claude Desktop，新增自定义供应商。
2. 填入你的本站 API Key 和站点地址。默认基础地址填写 `https://platform.spaceavid.com:50443`；CC Switch 会按所选 API 格式追加 API 路径。
3. 在“高级选项”选择与所用模型相符的 API 格式：
   - 供应商提供 Anthropic Messages 接口时，选择 **Anthropic Messages**；
   - 仅提供 OpenAI Chat 接口时，选择 **OpenAI Chat Completions**；
   - 使用响应式接口时，选择 **OpenAI Responses API**。
4. 选择本站可用的模型并保存、启用。非 Anthropic 格式需要开启 CC Switch 的代理和应用接管，由 CC Switch 完成格式转换。

不要开启“完整 URL 端点模式”，除非本站后续明确提供了不同于标准 `/v1/...` 的完整上游地址；常规 NewAPI 路由无需它。

## 4. 连通性检查与排错

配置完成后，先做一个低风险测试：在目标客户端发出“只回复 OK”。若失败，按下表排查。

| 现象 | 优先检查 |
| --- | --- |
| `401` / `403` | 令牌是否复制完整、是否过期、是否被禁用；不要使用账号密码替代 API Key。 |
| `404` / `405` | Codex 的 Base URL 是否为 `https://platform.spaceavid.com:50443/v1`；不要重复写成 `/v1/v1`。 |
| 获取模型失败 | 先在控制台确认令牌能看到模型；然后检查 Base URL 和网络。 |
| Claude 请求格式错误 | 在 CC Switch 高级选项切换正确的 API 格式，并确认代理 / 应用接管已启用。 |
| 已保存但应用未生效 | 在 CC Switch 启用供应商；使用统一供应商时执行“保存并同步”。 |
| 打不开配置链接 | 确认 CC Switch 已安装并运行；改用手动配置；不要将链接交给第三方代为打开。 |

## 5. 安全检查清单

- 截图前遮盖完整 API Key、配置链接参数、邮箱、余额和订单号；建议使用实心马赛克而不是半透明模糊。
- 不在 Git、聊天群、工单或公开文档中粘贴 `sk-...`、`Bearer ...`、`ccswitch://...`。
- 发现泄露时：**立刻删除该令牌 → 新建令牌 → 更新 CC Switch 配置 → 测试连接**。
- 使用统一供应商前先确认要同步的应用，避免将工作令牌写入不相关的本地客户端。

## 相关入口

- [V-Token 控制台](https://platform.spaceavid.com:50443)
- [CC Switch 下载页](https://ccswitch.io/zh/download)
- [CC Switch 供应商管理文档](https://ccswitch.io/zh/docs?section=providers)
