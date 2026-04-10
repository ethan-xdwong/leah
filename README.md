# llm-wiki Vaults

[![English](https://img.shields.io/badge/language-English-blue)](./README.md)
[![简体中文](https://img.shields.io/badge/language-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-lightgrey)](./README.zh-CN.md)

This repository provides two blank Obsidian vaults for practicing the `llm-wiki` approach described in Andrej Karpathy's gist, [llm-wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). The core idea is to keep raw source capture, durable wiki pages, and agent operating rules distinct so knowledge can compound over time.

The repository defaults to English:

- [`vault/`](./vault/) is the default English vault.
- [`vault-zhCN/`](./vault-zhCN/) is the Chinese vault.
- [`README.zh-CN.md`](./README.zh-CN.md) is the Chinese repository entry point.

## Structure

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

## English Vault

The default vault is [`vault/`](./vault/).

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

## Chinese Vault

The Chinese vault is [`vault-zhCN/`](./vault-zhCN/).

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

## Obsidian + Claudian

1. Clone or download this repository.
2. Open either `vault/` or `vault-zhCN/` as a vault in Obsidian.
3. In Claudian, point your working context at the same repository.
4. Use the matching system prompt as your baseline:
   - English: [`vault/30-rules/claudian-system-prompt.md`](./vault/30-rules/claudian-system-prompt.md)
   - Chinese: [`vault-zhCN/30-规则/claudian-system-prompt.md`](./vault-zhCN/30-规则/claudian-system-prompt.md)
5. When giving Claudian a task, tell it which vault it should operate on.
6. For new material, have Claudian capture it into the raw layer first.
7. For topic maintenance, have Claudian check for an existing wiki page before creating a new one.

Example prompts:

```text
Read vault/30-rules/usage-rules.md and vault/30-rules/capture-source.md first, then capture this source into vault/10-raw/inbox/.
```

```text
Read vault-zhCN/30-规则/usage-rules.md and vault-zhCN/30-规则/promote-to-wiki.md first, then update the matching page in vault-zhCN/20-知识库/.
```

## Notes

- Use `vault/` if you want English paths, English rules, and English prompt docs.
- Use `vault-zhCN/` if you want localized Chinese paths and Chinese operating docs.
- Both vaults keep frontmatter keys in English for portability.
- Neither vault ships with sample knowledge pages.
