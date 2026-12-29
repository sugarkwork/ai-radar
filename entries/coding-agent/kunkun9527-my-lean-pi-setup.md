---
name: "My Lean Pi Setup"
genre: "coding-agent"
url: "https://github.com/kunkun9527/my-lean-pi-setup"
repo: "kunkun9527/my-lean-pi-setup"
license: "unknown"
stars: 61
language: "JavaScript"
created: "2026-08-30"
updated: "2026-12-19"
forks: 3
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 57
size_kb: 194
archived: false
flags: ["unverified"]
risk_notes: "READMEのトークン削減値は作者が記載した計測結果で、ここでは独立に再計測していない。記載の計測はPi 1.4.0上での文字数からの推定であり、実際の請求トークン数ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/GitTrend0x/status/2137443520239616190"]
fetched_at: "2026-12-29T01:59:02.307575+00:00"
---

# My Lean Pi Setup

## 出来ること

- Pi向けの軽量版拡張4種、長文脈管理拡張の選択肢2種、トークン使用量の確認ツール、Piのベースプロンプトを短くするツール、AGENTS.mdテンプレートをまとめている。READMEは、軽量版拡張についてツールのスキーマ・説明・注入プロンプトを短縮すると説明している。

## 目的・背景

- 作者は、各リクエストで送る不要なコンテキストを減らす目的で日常利用するPiの構成を公開している。READMEには拡張の起動時コンテキスト比較と計測方法が記載されている。

## 依存関係

- Pi coding agentと各拡張・ツールを利用する構成。READMEはPi 1.4.0でのベンチマークを記載している。個々の拡張の詳細な設定は各リポジトリのREADMEを参照するよう案内している。

## 実行条件

- README記載の計測では、各バリアントを空の作業ディレクトリ、home、Pi agent directoryを使う一時プロセスで実行。組み込みツール、skills、context files、履歴、ユーザーメッセージ、他の拡張、runtime UI、slash commandsは集計対象外。トークン数は文字数を4で割って切り上げた推定値で、請求トークン数ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの順序に沿って、まず `pi install npm:pi-context-view` で現在のトークン使用量を確認し、次に `pi install npm:@ssk_dev/pi-docs-slim` でPi本体のプロンプトを短縮する。続けて必要な軽量拡張を `pi install npm:@ssk_dev/pi-subagents-lean`、`pi install npm:@ssk_dev/pi-web-access-lean`、`pi install npm:@ssk_dev/rpiv-ask-user-question-lean`、`pi install npm:@ssk_dev/rpiv-todo-lean` から選んで導入する。長時間セッション向け拡張は `pi-context-logbook` と `billion-context-pi-lean` のどちらか一方を選び、導入後に `pi-context-view` で再計測する。元版と軽量版を同時に読み込むと同じツールが二重登録されるため、片方だけを導入する。

## 変更履歴

- 2026-12-29: 初回登録
