---
name: "StyleSeed"
genre: "coding-agent"
url: "https://github.com/bitjaru/styleseed"
repo: "bitjaru/styleseed"
license: "MIT"
stars: 1119
language: "JavaScript"
created: "2026-04-07"
updated: "2026-12-18"
forks: 104
open_issues: 27
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 79
size_kb: 83262
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された120セルのベンチマーク結果（ゲート使用時にCodex・Claude Codeとも+5.3ポイント）はREADME上の報告であり、ここでは独立検証していません。既定のインストールコマンドは可変のmainを参照するとREADMEに記載されています。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xclayo/status/2132607885041426920"]
fetched_at: "2026-12-26T17:57:28.316387+00:00"
---

# StyleSeed

## 出来ること

- READMEによると、StyleSeedは選択したデザインルールをまとめ、コーディングエージェントが画面ごとに参照できるようにします。画面をレンダリングして採点し、80点未満なら提示前に修正するよう促すゲートを備えています。チェック対象には色の役割、アイコン、カードの強弱、背景、文字サイズ、色のトークン利用などが含まれます。READMEは74のルールを収録すると説明しています。

## 目的・背景

- 作者は、専門家の判断を繰り返し適用できる指示にし、単一の美的基準を押しつけないことを目的として掲げています。READMEは120個のレンダリング済みベンチマークセルでゲート使用時にCodexとClaude Codeが各+5.3ポイント改善したと報告しています。これはREADME記載の結果で、独立検証ではありません。READMEもスコアは人によるデザイン承認の代わりにならないとしています。

## 依存関係

- README記載の導入手順にはNode.js/npmが必要です。

## 実行条件

- READMEの最短手順はプロジェクトフォルダのターミナルからnpxでスキルをコピーして導入し、CodexまたはClaude Codeの新しいセッションで呼び出す方法です。ほかのエージェントではskillsの対話型インストーラーを使う手順が案内されています。固定版で評価する場合はv5.0.0のリリースアーカイブを使うようREADMEに記載があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクトフォルダで `npx -y skills add bitjaru/styleseed -a codex claude-code -y --copy` を実行します。導入後、Codexでは `$styleseed Help improve this screen. Preserve our existing design choices and show me what needs a decision.`、Claude Codeでは `/styleseed Help improve this screen. Preserve our existing design choices and show me what needs a decision.` と依頼します。スキルが表示されない場合は新しいセッションを開始します。

## 変更履歴

- 2026-12-26: 初回登録
