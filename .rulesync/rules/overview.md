---
root: true
targets:
  - '*'
globs:
  - '**/*'
---
# NITYC-MCC-Tools

`AGENTS.md` と各ツール用の rules は `.rulesync/` から `npx --yes rulesync@55.0.0 generate` で作る。`CLAUDE.md` は生成しない。Claude も Grok も `AGENTS.md` を毎回読む。直すときは `.rulesync/` を編集してから生成する。生成物は直接編集しない。

## プロジェクト概要

このリポジトリの概要・構成・スキルの説明は `README.md` に記載されている。作業の文脈を把握する際に参照すること。class- プレフィックスのスキル群の実行順序・ユースケースも README に記載されている。

## 言語設定

日本語でやり取りしてください。
