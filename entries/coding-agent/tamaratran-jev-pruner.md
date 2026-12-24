---
name: "jev-pruner"
genre: "coding-agent"
url: "https://github.com/tamaratran/jev-pruner"
repo: "tamaratran/jev-pruner"
license: "MIT"
stars: 172
language: "TypeScript"
created: "2026-09-18"
updated: "2026-09-30"
forks: 13
open_issues: 17
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 24
size_kb: 990
archived: false
flags: ["unverified"]
risk_notes: "提供されたREADME本文ではCodex向け節の内容を確認できず、Codexでの導入・利用条件は未確認。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2123046207379427737"]
fetched_at: "2026-12-24T06:25:22.600358+00:00"
---

# jev-pruner

## 出来ること

- Bashコマンドの実行後、結果がメインLLMに渡る前にJevで出力を評価し、後続の会話に持ち込む出力を整理する。READMEによると、推定10,000トークン以下のstdoutはそのまま通し、エラー、JSON/XML/YAML/diff/binary、認識されたドキュメント・ソースコード・逆アセンブル出力などは保持する。要約は生成しない。

## 目的・背景

- 長いBash出力が後続ターンに持ち込まれる量を減らすためのClaude Codeプラグイン。READMEはCodex向けの導入・利用案内にも言及しているが、提供本文では該当節の手順を確認できない。

## 依存関係

- 出力の評価にTypeSafeのJevを使用する。READMEで確認できる範囲では、Jevへの要求には会話履歴、コマンド、出力チャンク等が含まれる。導入依存パッケージの全容は提供された本文から確認できない。

## 実行条件

- Claude CodeのBashツールを包むtool.callフックとして動作する。推定トークン数はraw stdoutに対するestimateTokensで判定し、正確なモデル用トークナイザーではない。READMEは履歴をClaude Codeのsession.messages()から取得すると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに示された処理の流れは、Claude CodeがBashコマンドを実行し、フックがstdoutを判定してJevでチャンクを評価し、残す出力をClaudeへ返すというもの。10,000推定トークン以下はJevに送らずそのまま通す。Codex向けの具体的な導入手順は提供本文では確認できない。

## 変更履歴

- 2026-12-24: 初回登録
