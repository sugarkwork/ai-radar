---
name: "Weave Router"
genre: "model-serving"
url: "https://github.com/weave-os/router"
flags: ["unverified"]
risk_notes: "投稿にある「50msで選択」「モデル費用を40%–70%削減」は公式READMEで根拠を確認できず、未確認。READMEはmanaged routerを推奨し、セルフホストのHMMは学習・オンライン学習・レジストリを含まない固定版と説明している。"
repo: "weave-os/router"
stars: 6533
forks: 338
open_issues: 492
size_kb: 46802
language: "Go"
created: "2026-04-27"
updated: "2026-12-26"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2132721315358404871"]
fetched_at: "2026-12-26T10:37:19.221723+00:00"
---

# Weave Router

## 出来ること

- 公式READMEによると、Weave RouterはAPIリクエストごとにモデルを選択するプロキシ。Anthropic、OpenAI、Gemini APIに対応し、ストリーミング、ツール呼び出し、画像入力をサポートする。READMEにはClaude Code、Codex、Copilot、OpenCode、Pi向けのセットアップコマンドがある。

## 目的・背景

- READMEは、コーディングツールや独自アプリからモデルを利用するためのルーターとして説明している。ホスト済みルーターを使う方法と、自分のプロバイダーキーでセルフホストする方法がある。投稿にある費用削減率や選択時間は確認できていない。

## 依存関係

- ホスト済みルーターのセットアップにはNode.js 18以降が必要。セルフホストにはDocker、Go 1.26以降、プロバイダーAPIキー、ローカルのリポジトリが必要とREADMEに記載されている。

## 実行条件

- ホスト済み構成は `npx @weave-os/router` からセットアップできる。セルフホストの開発用セットアップは `make full-setup` を使うが、READMEはこれを本番環境にデプロイしないよう明記している。本番向けセルフホスト手順は別のガイドを参照するよう案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ホスト済み構成では `npx @weave-os/router --codex` のように対象ツールのオプションを付けて実行する。Codexの設定を元のプロバイダーに戻すコマンド例は `npx @weave-os/router off --codex`。

## 変更履歴

- 2026-12-26: 初回登録
