# llm-wiki Vaults

[![English](https://img.shields.io/badge/language-English-lightgrey)](./README.md)
[![简体中文](https://img.shields.io/badge/language-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-blue)](./README.zh-CN.md)

这个仓库提供两套空白的 Obsidian vault，用于实践 Andrej Karpathy 在 [llm-wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) 中描述的方法：把原始资料、长期知识页和 agent 操作规则分开，让知识库能够持续积累。

仓库默认以英文为主：

- [`vault/`](./vault/) 是默认英文 vault。
- [`vault-zhCN/`](./vault-zhCN/) 是中文 vault。
- [`README.zh-CN.md`](./README.zh-CN.md) 是中文入口。

## 结构

```text
.
  README.md
  README.zh-CN.md
  vault/
    10-raw/
    20-wiki/
    30-rules/
  vault-zhCN/
    10-原始资料/
    20-知识库/
    30-规则/
```

## 英文 Vault

默认 vault 位于 [`vault/`](./vault/)。

```text
vault/
  10-raw/
    articles/
    concepts/
    inbox/
    tools/
    videos/
  20-wiki/
    concepts/
    indexes/
    methods/
    projects/
    tools/
  30-rules/
    capture-source.md
    claudian-system-prompt.md
    page-template.md
    promote-to-wiki.md
    update-existing-topic.md
    usage-rules.md
```

## 中文 Vault

中文 vault 位于 [`vault-zhCN/`](./vault-zhCN/)。

```text
vault-zhCN/
  10-原始资料/
    文章/
    概念/
    工具/
    收件箱/
    视频/
  20-知识库/
    概念/
    方法/
    工具/
    项目/
    索引/
  30-规则/
    capture-source.md
    claudian-system-prompt.md
    page-template.md
    promote-to-wiki.md
    update-existing-topic.md
    usage-rules.md
```

## Obsidian + Claudian 使用方法

1. 克隆或下载这个仓库。
2. 在 Obsidian 中把 `vault/` 或 `vault-zhCN/` 打开为一个 vault。
3. 在 Claudian 中把工作目录指向同一个仓库。
4. 选择对应的系统提示词作为基础：
   - 英文：[`vault/30-rules/claudian-system-prompt.md`](./vault/30-rules/claudian-system-prompt.md)
   - 中文：[`vault-zhCN/30-规则/claudian-system-prompt.md`](./vault-zhCN/30-规则/claudian-system-prompt.md)
5. 给 Claudian 下任务时，明确说明它应该操作哪一个 vault。
6. 处理新资料时，让 Claudian 先写入原始资料层。
7. 维护主题时，让 Claudian 先检查是否已有对应知识页，再决定更新还是新建。

示例提示词：

```text
先阅读 vault/30-rules/usage-rules.md 和 vault/30-rules/capture-source.md，再把这个来源整理到 vault/10-raw/inbox/。
```

```text
先阅读 vault-zhCN/30-规则/usage-rules.md 和 vault-zhCN/30-规则/promote-to-wiki.md，再更新 vault-zhCN/20-知识库/ 中对应的主题页。
```

## 说明

- 如果你希望使用英文路径、英文规则和英文提示词，使用 `vault/`。
- 如果你希望使用中文路径和中文操作文档，使用 `vault-zhCN/`。
- 两套 vault 的 frontmatter 字段都保持英文，便于迁移和工具兼容。
- 两套 vault 都不附带示例知识页。
