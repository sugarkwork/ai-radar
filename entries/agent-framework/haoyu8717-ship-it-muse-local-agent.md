---
name: "Muse Local Agent"
genre: "agent-framework"
url: "https://github.com/haoyu8717-ship-it/muse-local-agent"
repo: "haoyu8717-ship-it/muse-local-agent"
stars: 19
forks: 2
open_issues: 0
size_kb: 229
language: "Shell"
created: "2026-11-17"
updated: "2026-11-19"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 7
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2122906428872528294"]
fetched_at: "2026-12-23T12:41:35.780092+00:00"
---

# Muse Local Agent

## 出来ること

- 作者の説明では、Linux VMのエージェントからSSHトンネル経由でWindows-MCPに接続する。Windows側はUIAアクセシビリティツリーを利用する。Android側にはTasker、AutoX.js、Shizuku、scrcpyを組み合わせる。

## 目的・背景

- 複数端末を一つのエージェント構成で扱うためのMuseスキル。作者はWindows-MCPの接続にSSHトンネルを使用し、軽量呼び出しで約1.5〜2秒、スクリーンショットで約9秒と報告している。独立実測は未確認。

## 依存関係

- Muse、Windows-MCP、SSH、Tailscale。Android連携にはTasker、AutoX.js、Shizuku、scrcpyを使用する構成。

## 実行条件

- READMEの構成ではWindows 11のログインセッションでWindows-MCPを起動する。サーバーは127.0.0.1:8000でBearerトークンを使用し、VM側は127.0.0.1:18000経由で接続する。作者の環境ではVMのネットワーク制限により直接のTailscale接続を利用できなかったという。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、SKILL.mdとskill.yamlをMuseのカスタムスキルディレクトリ ~/workspace/custom-skills/muse-local-agent/ にコピーする。接続構成の詳細はSKILL.mdの「The verified local-agent stack — end-to-end recipe」を参照する。READMEではトンネル確認をデスクトップ操作の直前に行う構成を説明している。

## 変更履歴

- 2026-12-23: 初回登録
