# GitLens Private & AI Unlocked (19.8.3)

基于 GitLens 19.8.0/19.8.1 安装包修改并重新打包的版本（19.8.3），解锁私有仓库功能，并开放 **AI BYOK（自带 Base URL / API Key / 自定义模型）**。

## 内容

| 路径 | 说明 |
| --- | --- |
| `gitlens-private-ai-unlocked-19.8.3.vsix` | 可直接安装的 VSIX |
| `extension/` | 已打补丁的完整扩展目录 |
| `extension/dist/gitlens.js` | 桌面端主 bundle：授权、AI 账号/Pro 门槛、Provider 配置注入 |
| `extension/dist/ai.js` | 桌面端 AI Provider chunk：自定义模型列表 + API Key 校验放宽 |
| `extension/dist/browser/gitlens.js` | 浏览器端 bundle：上述逻辑同样已打补丁 |
| `checksums.sha256` | `extension/` 全部文件的 SHA-256 |

## 修改点

### 1. Commit Graph / Visual History / Worktrees
`accessCore(feature, repoPath)` 入口对以下 feature 直接返回 `{ allowed: true }`：

```
graph / timeline / worktrees
launchpad / startWork / startReview / associateIssueWithBranch
explain-changes / review-changes / review-orient
generate-create-cloudPatch / generate-stashMessage / generate-changelog
generate-create-pullRequest / generate-commits / generate-commitMessage
generate-searchQuery / conflict-resolution
```

> 说明：`launchpad`、`startWork` 等只是解除本地 Pro 门槛；其数据依赖 GitKraken 云端 Integrations，仍需 GitKraken 账号及对应平台连接。AI 与前三项为本地/自有端点直连，可实际使用。

### 2. AI 账号 / Pro 门槛
- `AIService.ensureFeatureAccess`（主 bundle 与 browser bundle）直接返回 `true`，跳过 Pro 计划检查。
- AI 模型选择前的账号拦截（`ensureAccount` quickpick）跳过，AI 启用状态下不再强制登录 GitKraken。
- 收集 BYOK API Key 时的 `requiresAccount` 账号弹窗跳过，保存自有 Key 前不再要求登录。
- OpenAI-Compatible Provider 的 API Key 校验放宽为任意非空字符串（原正则 `/(?:sk-)?[a-zA-Z0-9]{32,}/` 会拒绝部分中转站 Key）。

### 3. AI 自定义模型
- 新增设置 `gitlens.ai.openaicompatible.models`（默认 `[]`）：向 `openaicompatible` 的内置模型下拉列表追加自定义模型。
  - 字符串形式：`"deepseek-chat"`
  - 对象形式：`{ "id": "qwen3-coder", "name": "Qwen3 Coder", "maxInput": 262144, "maxOutput": 32768 }`（`maxInput` 默认 `128000`，`maxOutput` 默认 `16384`）
- 主 bundle 的 `createAIProviderContext().getProviderConfig` 会把该设置附加到 Provider 配置上；`ai.js` 的 `OpenAICompatibleProvider.getModels()` 合并并去重。

## 校验

- 全部 bundle `node --check` 通过
- VS Code 1.151.1 CLI 安装测试通过
- `OpenAICompatibleProvider.getModels()` 抽取单测通过（字符串模型、对象模型、去重）
- VSIX SHA-256：`2aa8794051cc7ff07a8a99547f546e1b38db8c3af19abc4041892bb71b78caae`

## 安装

```bash
"/Applications/Visual Studio Code.app/Contents/Resources/app/bin/code" \
  --install-extension gitlens-private-ai-unlocked-19.8.3.vsix --force
```

扩展 ID 仍为 `eamodio.gitlens`，会覆盖官方 GitLens。防自动更新：
- `~/.vscode/extensions/extensions.json` 中该扩展 `metadata.pinned: true`
- VS Code 全局状态库 `state.vscdb` 的 `ItemTable`：`extensions.donotAutoUpdate = ["eamodio.gitlens"]`

## AI BYOK 配置步骤（自有地址 + Key + 模型）

1. `settings.json` 添加：

```json
{
  "gitlens.ai.model": "openaicompatible:deepseek-chat",
  "gitlens.ai.openaicompatible.url": "https://your-relay.example.com/v1/chat/completions",
  "gitlens.ai.openaicompatible.models": [
    "deepseek-chat",
    { "id": "qwen3-coder", "name": "Qwen3 Coder", "maxInput": 262144, "maxOutput": 32768 }
  ]
}
```

2. 命令面板执行 `GitLens: Switch AI Provider/Model...`，选择 **OpenAI-Compatible Provider**，输入完整 `chat/completions` 地址与 API Key（存入 VS Code SecretStorage 的 `gitlens.openaicompatible.key`）。
   - 也可直接命令 `GitLens: Switch AI Provider/Model...` 后选择自定义模型；模型 ID 需出现在 `gitlens.ai.openaicompatible.models` 或内置列表中。
3. 在私有仓库测试：`GitLens: Explain Working Changes`、`GitLens: Generate Commit Message`、AI Review 等。

> 若使用 OpenAI 官方地址转发，也可以设置 `gitlens.ai.model: "openai:<model>"` + `gitlens.ai.openai.url`；Azure/Ollama 同理。


### 4. 本地网关免 Key（Magpie）
- `OpenAICompatibleProvider` 增加 `getApiKey()` 覆盖：当 `gitlens.ai.openaicompatible.url` 指向 `http://127.0.0.1:<port>/...`、`http://localhost:<port>/...` 或 `[::1]` 时直接返回 `"magpie"`，不发账号提示也不要求输入 Key（Magpie 本地网关 `http://127.0.0.1:3425/v1/chat/completions` 接受 `Bearer magpie`）。
- 已在 `settings.json` 中预置 Magpie 的 9 个模型：`tokenhub/claude-haiku-5-5`、`claude-opus-5-5`、`claude-sonnet-5-5`、`deepseek-flash`、`deepseek-v4.1-flash`、`gemini-4-neon`、`gpt-6.1-terra`、`gpt-6.2-sol`、`gpt-6.3-astra`。
- `gitlens.ai.model` 默认 `openaicompatible:tokenhub/deepseek-v4.1-flash`，`gitlens.ai.openaicompatible.url` 默认 `http://127.0.0.1:3425/v1/chat/completions`。

## 使用范围

本仓库为公开仓库，仅供个人学习与环境定制；GitLens 原始代码版权归 GitKraken 所有，详见 `extension/LICENSE.txt` 与 `extension/LICENSE.plus`。若官方升级后需重新应用补丁，可参考本 README 的修改点。
