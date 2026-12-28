---
name: "Sprite Tools"
genre: "mcp-server"
url: "https://github.com/trebeljahr/sprite-tools"
repo: "trebeljahr/sprite-tools"
license: "MIT"
stars: 5
language: "TypeScript"
created: "2026-04-24"
updated: "2026-12-10"
forks: 1
open_issues: 3
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 100
size_kb: 7611
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 取得済みリポジトリ情報のライセンス表示はMITだが、README冒頭のバッジはMIT + AGPL-3.0と記載。抜粋から適用範囲は確定できない。 README冒頭のライセンスバッジは「MIT + AGPL-3.0」と記載されている一方、取得済みリポジトリ情報はMIT。対象ファイルごとの適用範囲はこのREADME抜粋から確定できないため、利用前にLICENSEを確認すること。投稿者が述べた検出実験は独立検証していない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Maxdkhye/status/2137573924074611087"]
fetched_at: "2026-12-28T22:53:31.460083+00:00"
---

# Sprite Tools

## 出来ること

- PNGシートのSheet Lintでframe bleed、alpha fringe、pivot jumpsなどを検査し、検出箇所をシート上に表示できる。CLIでは `sprite-tools lint unknown-sheet.png --format text` のように実行でき、MCPサーバーとしても利用可能。READMEは衝突ポリゴン、pivot、アニメーションタグの生成や、Godot・Unity・Aseprite・Phaser向けの書き出しも案内している。

## 目的・背景

- 既存の画像やアニメーション素材から、ゲームエンジンへの取り込みに使うメタデータを作成・検査するツール。投稿者は、ピクセルアートのフレーム間の位置ずれを検出する用途を紹介している。

## 依存関係

- README記載のCLI/MCPサーバー導入にはNode.js 20以上とpnpmが必要。動画機能にはffmpegとffprobeが必要とされている。

## 実行条件

- READMEによると、Web版はアカウントなしで利用でき、画像は任意のAI機能を開始しない限りページ内に留まる。CLIとMCPサーバーは現時点でnpm公開されておらず、ソースチェックアウトからビルドする手順が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Web版のSheet Lint（https://sprites.trebeljahr.com/lint）でシートを確認するか、ローカルでは `sprite-tools lint unknown-sheet.png --format text` を実行する。投稿者は細かなpivot driftについて、CLIまたはMCPで検出閾値を調整する手順を紹介している。投稿文の例では `maxDeviationFraction` と `maxStepFraction` をともに0.04に設定し、異常フレームを確認してから整数ピクセル移動で補正する。

## 変更履歴

- 2026-12-28: 初回登録
