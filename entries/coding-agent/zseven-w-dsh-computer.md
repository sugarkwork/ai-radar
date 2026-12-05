---
name: "DSH Computer"
genre: "coding-agent"
url: "https://github.com/ZSeven-W/dsh-computer"
repo: "ZSeven-W/dsh-computer"
stars: 3
forks: 0
open_issues: 0
size_kb: 524
language: "JavaScript"
created: "2026-08-24"
updated: "2026-09-24"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 32
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/FiniYang/status/2119443830038831384"]
fetched_at: "2026-11-22T13:22:24.850014+00:00"
---

# DSH Computer

> 出典の確認日時: 2026-11-22 13:21 UTC ～ 2026-11-22 13:22 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- macOSアプリのAccessibility情報を観測し、短時間有効な不透明参照を使ってクリック、フォーカス、文字入力、キー操作、スクロールを行う。対象ウィンドウの画像観測と、観測画像上の座標を使ったクリック・ドラッグ・スクロールにも対応する。READMEによると、画面観測と操作は同じ観測ロックを使い、操作前に対象の識別情報を再確認する。画像上の操作は常にホスト承認を要求し、実行後の結果は再観測で確認するまでunknownとして扱う。

## 目的・背景

- READMEは、ウィンドウ移動、アプリ再起動、プロセスIDの再利用、動的UIの変更、複数Agentの同時操作により、以前の画面観測を後の操作権限として使う危険を挙げている。このドライバーは観測結果を短時間で失効する参照として扱い、操作前にアプリ・プロセス・ウィンドウ・対象要素を再確認する設計を説明している。これらはREADMEに記載された設計・機能の説明であり、独立した実機検証ではない。

## 依存関係

- README記載の実行環境はmacOSとNode.js >=24.11.0。AccessibilityとScreen Recordingの準備状況を確認するツールがある。DSH attachmentsを通じた画像配信にはattachment/LLMサービスと画像対応モデルが必要で、利用可能なモデル経路が不明またはテキスト専用の場合は画像観測が失敗するとREADMEにある。

## 実行条件

- README記載のパッケージ名は@zseven-w/dsh-computer、ローカル候補バージョンは0.1.0-rc.3。macOS上で動作し、Node.jsは>=24.11.0が必要。READMEにはリリース未公開との記載がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startでは、ローカル候補を使い、実行環境とmacOSのAccessibilityおよびScreen Recordingの準備状況を確認してから、アプリを特定して観測する流れが示されている。提供されるツールの概要はREADMEのTools節にある。添付されたREADME抜粋にはQuick startの具体的なコマンドが含まれていないため、ここでは記載しない。

## 変更履歴

- 2026-12-05: 初回登録
