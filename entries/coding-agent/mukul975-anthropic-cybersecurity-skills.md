---
name: "Anthropic Cybersecurity Skills"
genre: "coding-agent"
url: "https://github.com/mukul975/Anthropic-Cybersecurity-Skills"
repo: "mukul975/Anthropic-Cybersecurity-Skills"
license: "Apache-2.0"
stars: 37902
language: "Python"
created: "2026-02-25"
updated: "2026-12-10"
forks: 4661
open_issues: 93
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 9136
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿は817個・29分野と述べるが、対象リポジトリのREADMEは818個・34分野と記載している。本文ではREADME記載の値を採用。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/shenxiankk/status/2121208202713038851"]
fetched_at: "2026-12-21T03:55:03.373716+00:00"
---

# Anthropic Cybersecurity Skills

## 出来ること

- READMEによると、MITRE ATT&CKやNIST CSFなどの枠組みに対応づけたサイバーセキュリティ技能を、AIエージェント向けに提供する。脅威ハンティング、インシデント対応、フォレンジック、レッドチームなどを含むと説明されている。README記載の規模は818技能・34分野。これはリポジトリ作者の説明であり、各技能の実用性や結果は独立に確認していない。

## 目的・背景

- READMEは、AIエージェントがセキュリティ調査で利用できる技能ライブラリとして説明している。プロジェクトはコミュニティ作成で、Anthropic PBCとは提携していないと明記。攻撃的・デュアルユースの手法も含み、作者は所有するシステムまたは明示的な書面許可のある対象での利用を求めている。

## 依存関係

- READMEは技能がagentskills.ioのオープン標準に従うと説明している。個別技能の依存関係はここに提供されたREADME本文からは確認できない。

## 実行条件

- READMEはClaude Code、GitHub Copilot、OpenAI Codex CLI、Cursor、Gemini CLI、およびagentskills.io互換プラットフォームで利用できると記載。個々の技能に必要なOS、外部ツール、権限などの条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の方法は二つ。推奨方法は `npx skills add mukul975/Anthropic-Cybersecurity-Skills`。Git経由の場合は `git clone https://github.com/mukul975/Anthropic-Cybersecurity-Skills.git` の後、`cd Anthropic-Cybersecurity-Skills`。導入後の設定や技能ごとの実行方法は提供されたREADME抜粋から確認できない。

## 変更履歴

- 2026-12-21: 初回登録
