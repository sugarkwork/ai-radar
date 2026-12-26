---
name: "claymation"
genre: "coding-agent"
url: "https://github.com/fournarin/claymation"
repo: "fournarin/claymation"
license: "MIT"
stars: 50
language: "JavaScript"
created: "2026-12-11"
updated: "2026-12-24"
forks: 4
open_issues: 2
commits_30d: 76
commit_cadence: "daily"
commits_90d: 76
size_kb: 136088
archived: false
flags: ["unverified"]
risk_notes: "作例や機能説明にある出力品質・動作・再現性は独立に確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132261709192814820"]
fetched_at: "2026-12-26T21:35:00.669450+00:00"
---

# claymation

## 出来ること

- READMEによると、coding agentに自然文で依頼し、three.jsコードで粘土風の3Dシーンを作成して、静止画・ループ動画・Webページ・ゲームに使える。GLB（モーション付き）やOBJへの出力、PNG最大4K、MP4・WebP・GIFの出力も説明されている。これらはREADME記載の機能であり、独立した実機検証結果ではない。

## 目的・背景

- READMEでは、生成結果がコードなので後から編集して再描画でき、同じシーンをWebページやゲームに使えることを用途として説明している。

## 依存関係

- READMEはthree.js 0.162を掲示している。個別の依存パッケージ一覧やバージョン固定の詳細は、提示されたREADME本文では確認できない。

## 実行条件

- READMEは「runs on a laptop CPU」と説明している。対応OSや具体的なCPU・メモリ要件は提示された本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入コマンドは `npx skills add fournarin/claymation`。Claude Code、Codex、Cursor、OpenCodeなどskills対応エージェントへの導入を案内している。Claude Codeでは `/plugin marketplace add fournarin/claymation` の後に `/plugin install claymation@claymation` を実行する手順も記載されている。

## 変更履歴

- 2026-12-26: 初回登録
