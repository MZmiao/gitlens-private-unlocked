# GitLens Private Unlocked (19.8.1)

GitLens 19.8.1 私有仓库解锁版：解除 **Commit Graph**、**Visual History**、**Worktrees** 的私有仓库 Pro 限制。

## 内容

| 路径 | 说明 |
| --- | --- |
| `gitlens-private-unlocked-19.8.1.vsix` | 可直接安装的 VSIX（基于官方 19.8.0 安装包修改后重新打包） |
| `extension/` | 解包后的完整扩展目录，已打补丁，可直接作为扩展目录使用 |
| `extension/dist/gitlens.js` | 桌面端主 bundle，`accessCore` 已加入放行逻辑 |
| `extension/dist/browser/gitlens.js` | 浏览器端主 bundle，同样已加入放行逻辑 |

## 修改点

`dist/gitlens.js` 与 `dist/browser/gitlens.js` 的 `accessCore(feature, repoPath)` 入口：

```js
async accessCore(e,t){let r=await this.getSubscription();
if("graph"===e||"timeline"===e||"worktrees"===e)return{allowed:!0,subscription:{current:r}};
...
```

仅放行 `graph` / `timeline` / `worktrees` 三个 feature，其余 Pro 功能（Launchpad、AI、Start Work、Integrations 等）逻辑保持不变。

`package.json` 与 `.vsixmanifest`：

- `version`: `19.8.0` → `19.8.1`
- `displayName`: `GitLens — Git supercharged (Private Unlocked)`

## 校验

- `node --check dist/gitlens.js` 与 `node --check dist/browser/gitlens.js` 通过
- VS Code 1.151.1 CLI 安装测试通过
- VSIX SHA-256: `26a3652691ec2cee67e12b512c1a75a969e2ce5b16fdb37f0fa4f7f775ef3b3a`

## 安装

```bash
code --install-extension gitlens-private-unlocked-19.8.1.vsix --force
```

扩展 ID 仍为 `eamodio.gitlens`，会覆盖官方 GitLens。为防止自动更新覆盖补丁：

- 将扩展标记为 pinned（`~/.vscode/extensions/extensions.json` 中 `metadata.pinned: true`）
- 在 VS Code 全局状态库 `state.vscdb` 的 `ItemTable` 写入：
  `extensions.donotAutoUpdate = ["eamodio.gitlens"]`

## 使用

私有仓库打开后，命令面板执行：

- `GitLens: Show Commit Graph`
- `GitLens: Show Visual File History`
- `GitLens: Show Worktrees View`

## 使用范围

本仓库为私有仓库，仅用于本机/授权环境的个人使用；GitLens 原始代码版权归 GitKraken 所有，详见 `extension/LICENSE.txt` 与 `extension/LICENSE.plus`。
