---
name: "Cheat on Content"
genre: "other"
url: "https://github.com/XBuilderLAB/cheat-on-content"
repo: "XBuilderLAB/cheat-on-content"
license: "MIT"
stars: 7687
language: "Python"
created: "2026-05-05"
updated: "2026-11-30"
forks: 992
open_issues: 21
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 13
size_kb: 488
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・効果や精度向上の主張は作者による説明で、独立した動作・効果検証は確認していない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/Shoumya23/status/2128781372731146712"]
fetched_at: "2026-12-05T10:23:43.915855+00:00"
---

# Cheat on Content

## 出来ること

- READMEによると、投稿前に内容を採点して成果を予測し、公開後にデータを記録・振り返り、評価基準を更新するためのコンテンツ制作者向けスキル。作者は、投稿ごとの記録と振り返りを通じて判断基準が改善すると説明しているが、改善幅は独立に検証されていない。

## 目的・背景

- 作者は、投稿後の結果を記録しないと経験から学びにくいという問題に対し、予測と公開後の結果を照合する運用ループを提案している。

## 依存関係

- READMEはClaude Codeを標準対応エージェントとして挙げ、Codexは `bash install.sh --codex`、両方は `bash install.sh --all` で導入できるとしている。実行環境やその他の依存関係はREADMEの記載だけでは確認できない。

## 実行条件

- README記載の導入手順は `git clone https://github.com/XBuilderLAB/cheat-on-content.git`、`cd cheat-on-content`、`bash install.sh`。最初の利用時はコンテンツプロジェクトで対応エージェントを開き、`初始化 cheat-on-content` または `init cheat-on-content` と入力する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- コンテンツプロジェクトで対応エージェントを使い、初期化を実行する。READMEには、日常操作として `score`（採点）、`start prediction`（公開前の予測と記録）、`retro`（公開3日後の振り返り）などの例がある。詳細な手順はREADMEが案内する `SKILL.md` を参照。

## 変更履歴

- 2026-12-05: 初回登録
