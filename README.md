---
title: Dev Agent Kit
description: Coding Agent 向けの共通指示・Skills・Agents を一元管理し、各リポジトリへ配布するツール
---

# Dev Agent Kit

日本語 | [English](README_en.md)

Coding Agent 向けの指示・Skills・Agents を一元管理するリポジトリです。Codex と Claude Code で共通の開発方針や作業手順を使えるよう、`agent-source/` にまとめたファイルを CLI で各リポジトリへ配布します。

## 1. 管理するもの

| 種類 | 内容 | 配布元 |
| --- | --- | --- |
| 共通指示 | 開発原則、計画の確認、検証範囲、言語方針など | [agent-source/instructions/AGENTS.md](agent-source/instructions/AGENTS.md) |
| 言語別の指示 | Python、Markdown、Shell の編集ルール | [agent-source/instructions/](agent-source/instructions/) |
| Skills | リポジトリ調査、実装計画、品質チェックなどの作業手順 | [agent-source/skills/](agent-source/skills/) |
| Agents | 構成・実装箇所・不具合・変更影響の調査、計画レビューなどを担う専門エージェント | [agent-source/agents/](agent-source/agents/) |

共通の内容は配布元で管理し、CLI がツールごとの配置先や Agent 定義の形式に合わせて出力します。Claude Code 固有の指示は [agent-source/instructions/CLAUDE.md](agent-source/instructions/CLAUDE.md) で管理します。

## 2. 対象リポジトリへ導入する

このリポジトリを取得し、`uv` と Python 3.14 以上を利用できる環境で、リポジトリのルートから実行します。

```bash
uv sync
uv run dev-agent-kit --target-dir /path/to/repository
```

既定では Codex と Claude Code のすべてに向けてファイルを生成します。`--target-dir` を省略すると、現在のディレクトリに配布します。

### 出力先

以下は対象リポジトリのルートからの相対パスです。

| 対象 | 出力先 |
| --- | --- |
| 常に生成 | `AGENTS.md`、`.agents/instructions/*.md` |
| いずれかのツールが有効 | `.agents/skills/`, `.agents/agents/` |
| Codex | `.codex/agents/*.toml` |
| Claude Code | `.claude/CLAUDE.md`、`.claude/skills/`、`.claude/agents/*.md` |

`.claude/CLAUDE.md` はルートの `AGENTS.md` を参照します。

### 配布対象を選ぶ

`--disable-codex`、`--disable-claude-code` で各ツール向けの出力を無効にできます。たとえば、Codex 向けだけを生成する場合は次のように実行します。

```bash
uv run dev-agent-kit --target-dir /path/to/repository --disable-claude-code
```

すべてのツールを無効にしても、`AGENTS.md` と `.agents/instructions/*.md` は生成されます。配布元を変更する場合は `--source-dir /path/to/agent-source` を指定します。既定の配布元は `./agent-source` です。

### 既存ファイルを更新する

出力先に同じ内容のファイルがあれば、そのまま扱います。異なる内容のファイルがある場合はエラーになります。差分を確認し、上書きする場合だけ `--force` を指定してください。

```bash
uv run dev-agent-kit --target-dir /path/to/repository --force
```

配布はファイル単位で進むため、途中でエラーになった場合も、それ以前に出力されたファイルは残ります。配布元から削除したファイルや、無効にしたツールの既存ファイルは自動削除されません。

Claude Code は `.claude/agents` と `.claude/skills` から `.agents/` 配下の対応するディレクトリへの相対シンボリックリンクを使います。既存リポジトリでは、同じ場所に実ディレクトリがあれば内容を確認して退避し、CLI を再実行してください。維持する独自ファイルは共有ディレクトリに統合してください。実行環境にはリンク作成に対応したファイルシステムと権限が必要です。

## 3. 指示・Skills・Agents を更新する

共通の指示や作業手順を変更する際は、`agent-source/` 内の該当ファイルを編集し、CLI で対象リポジトリへ再配布します。Skills に付属するテンプレートなども配布されます。

このリポジトリ自身に反映する場合は、差分を確認したうえで次を実行します。

```bash
uv run dev-agent-kit --target-dir . --force
```

配布先で生成ファイルを直接編集した場合、その変更は配布元には反映されません。次回の `--force` による上書き対象になるため、継続して共有したい変更は配布元で管理してください。

### 主な Skills

| Skill | 役割 |
| --- | --- |
| `repository-research` | 特定の疑問を根拠とともに調査するか、リポジトリ全体の概要を作成・更新する |
| `implementation-plan` | 根拠に基づき、変更箇所・実装順序・検証方法を整理する |
| `implementation-review` | 実装を要件に照らし、回帰やテストの不足を確認する |
| `verify-changes` | 依頼や変更範囲に応じて、リポジトリのラッパーで検証する |

通常の実装依頼では、必要な調査・計画・実装・検証を続けて進めます。スコープや互換性など、ユーザーの判断が必要な重要事項が未解決の場合に確認します。

調査、計画、レビューだけを依頼した場合は、その結果を返します。計画は通常会話内で共有し、依頼された場合や引き継ぎに必要な場合にファイルへ保存します。検証は変更に直接関係する範囲から始め、共有 API や CI などへの影響に応じて広げます。

独立した調査が役立つ場合は `repository-investigator` に、重要な変更や計画の独立レビューには `code-reviewer` に委譲できます。どちらも読み取り専用です。調査結果の取りまとめと修正は、作業を依頼されたエージェントが担当します。

`verify-changes` は `scripts/pre-commit/` のラッパーを使用します。配布先に対応するラッパーを用意するか、そのリポジトリで実行できるチェックに合わせてスキルを調整してください。

## 4. このリポジトリの開発・検証

配布 CLI は Python で実装し、依存関係は `uv` で管理しています。VS Code Dev Container と Docker の設定も含まれています。

### 品質チェック

`scripts/pre-commit/` の専用ラッパーを使用します。変更に関係するファイルやテストから確認してください。

```bash
./scripts/pre-commit/pytest.sh tests/test_agent_distribution.py
./scripts/pre-commit/ruff-check.sh src/dev_agent_kit tests
./scripts/pre-commit/ruff-format.sh --check src/dev_agent_kit tests
./scripts/pre-commit/mypy.sh src/dev_agent_kit
```

確認のみの場合は読み取り専用のオプションを使います。自動修正が必要な場合に限り、対象を絞って Ruff の `--fix` や書き込みを伴うフォーマットを実行してください。

ラッパーは現在の環境の PATH にあるツールを使います。ホストで実行する場合は、開発依存関係、ShellCheck、shfmt を用意してください。

`pytest.sh` は終了コード `5`（テスト未収集）を成功として扱いますが、その場合はテストが実行されていません。

### 主なディレクトリ

| パス | 用途 |
| --- | --- |
| `agent-source/` | 指示・Skills・Agents の配布元 |
| `src/dev_agent_kit/` | 配布 CLI とツール別の出力処理 |
| `tests/` | 配布処理などのテスト |
| `.agents/`、`.codex/agents/`、`.claude/` | このリポジトリで使用する配布済みファイル |
| `scripts/pre-commit/` | 品質チェック用ラッパー |
| `.devcontainer/`、`docker/` | このリポジトリの開発環境 |
