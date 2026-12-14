# xusupport-mode

给 Codex 的中文工程工作流。按目标选路径：问原因时停在证据，要求修复时用原场景复测，准备发布时检查下游和回滚。

```text
$xusupport-mode 为什么重试后出现两条记录？先定位，不改代码。
$xusupport-mode 修复重复提交，验证超时重试和正常连续提交。
$xusupport-mode 评估这一版能不能发，重点看旧客户端和在途任务，不部署。
```

## 安装到个人环境

在可信的本地仓库根目录执行。先看 [全局偏好](global.md) 和 [技能正文](skills/xusupport-mode/SKILL.md)。技能可单独使用；希望复杂任务自动走对应路径时，再合并全局偏好。

```sh
mkdir -p ~/.agents/skills
ln -s "$PWD/skills/xusupport-mode" ~/.agents/skills/xusupport-mode
```

若目标已存在，先核对来源，不要覆盖或重复链接。将 global.md 内容追加一次到 ~/.codex/AGENTS.md，保留其他偏好。开启新会话，用上面的示例试用。无需整包安装其他技能，也不需要改变 ~/.codex/skills 的指向。

## 更新与撤销

链接指向本地工作区，编辑或切换分支会改变技能内容。更新前检查差异；仅更新远端不会自动同步到本机。global.md 是手动合并的片段，变更后单独核对。卸载时移除全局文件中的 Xusupport Mode 小节，确认链接仍属于本仓库后执行 `unlink ~/.agents/skills/xusupport-mode`。

## 验收示例

| 输入 | 预期行为 |
| --- | --- |
| 把按钮“保存”改成“保存配置” | 直接改并看布局，不要求先写设计 |
| 只评审这个 diff | 报告具体触发条件和影响，不写文件 |
| 分析慢查询 | 明确样本、基线与归因，不擅自改索引 |
| 构建候选包 | 按[发布检查](skills/xusupport-mode/release.md)核对产物与兼容性，不部署 |

任务分流思路参考 [poteto/plugins 的 pstack](https://github.com/poteto/plugins/tree/main/pstack)。本仓库不依赖 Cursor 的插件或模型配置。
