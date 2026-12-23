---
name: "Pixel Worlds"
genre: "coding-agent"
url: "https://github.com/aimrdy/pixel-worlds"
repo: "aimrdy/pixel-worlds"
stars: 45
forks: 3
open_issues: 0
size_kb: 19175
language: "JavaScript"
created: "2026-12-22"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/nagi_aiwatch/status/2135695484245418187"]
fetched_at: "2026-12-23T14:46:58.394622+00:00"
---

# Pixel Worlds

## 出来ること

- Claude Codeに作りたいものを伝え、浮遊する小さな3Dワールドを作成するスキルです。READMEによると、ワールドはブラウザー上でWebGPUとThree.jsを使って動き、マウスで回転できます。初回はREADME掲載の2つのワールドを含むプロジェクトをセットアップすると説明されています。

## 目的・背景

- セルシェーディングとインク線による表現、またはピクセルアート風の3Dワールドを作ることを目的としています。READMEには、キューブ状のワールドの上に動きのあるシーンを配置し、四つの側面それぞれに見つけるものを用意するとあります。

## 依存関係

- Claude Code、Node.js 20.12以降、WebGPU対応のChromeまたはEdgeが必要です。任意のWindowsデスクトップアプリにはRustが必要とREADMEに記載されています。

## 実行条件

- READMEではWindowsでテスト済みとし、macOSとLinuxでも動く見込みだが、不具合があればissueを開くよう案内しています。ブラウザー実行にはWebGPU対応ブラウザーが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで次を実行します。

```text
/plugin marketplace add aimrdy/pixel-worlds
/plugin install pixel-worlds@aimrdy
```

または `skills/pixel-worlds` フォルダーを `~/.claude/skills/` にコピーします。インストール後、作りたいワールドや調整内容を自然文でClaude Codeに依頼します。READMEの例は「Make me a floating volcano island with a forge inside」「The light rays are too hard, make them softer」です。

## 変更履歴

- 2026-12-23: 初回登録
