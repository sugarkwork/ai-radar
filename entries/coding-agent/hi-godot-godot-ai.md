---
name: "Godot AI"
genre: "coding-agent"
url: "https://github.com/hi-godot/godot-ai"
repo: "hi-godot/godot-ai"
license: "MIT"
stars: 3659
language: "GDScript"
created: "2026-04-12"
updated: "2026-11-22"
forks: 199
open_issues: 32
commits_30d: 95
commit_cadence: "daily"
commits_90d: 100
size_kb: 36602
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/dextune/status/2124707009593254172"]
fetched_at: "2026-11-23T12:37:27.592895+00:00"
---

# Godot AI

> 出典の確認日時: 2026-11-23 12:36 UTC ～ 2026-11-23 12:37 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、Godot AIはClaude Code、Codex、CursorなどのMCPクライアントを稼働中のGodotエディタに接続する。46ツール・120超の操作でシーン作成、ノードやスクリプトの編集、シグナル接続、UI・マテリアル・アニメーション・パーティクル・カメラ・環境設定を行う。GDScriptは構文検証やホットリロード等に対応し、C#はテキスト編集とシンボル表示に限られ、.NETのビルドやコンパイラエラー報告は行わない。

## 目的・背景

- 稼働中のGodotエディタをMCP経由で操作し、コーディングエージェントなどからゲームプロジェクトの構築・編集を行えるようにするアドオン。READMEは利用統計として月間アクティブインストール数やツール呼び出し数を掲げているが、匿名テレメトリーに基づく配布者の報告値であり、独立検証値ではない。

## 依存関係

- README記載の導入要件はGodot 4.7以降、Pythonサーバーを実行するuv、およびMCPクライアント。

## 実行条件

- GodotのAssetLibから、またはGitHub Releaseをプロジェクト内のaddons/godot_ai/へ導入し、Project Settings → Pluginsで有効化する。Godot AIドックのConfigureからMCPクライアントを設定し、必要に応じてクライアントを再起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. uvをインストールする。2. Godot AssetLibまたはGitHub Releaseからアドオンを導入する。3. Project → Project Settings → Plugins → Godot AIで有効化する。4. Godot AIドックで対象クライアントのConfigureを押し、設定を反映する。

## 変更履歴

- 2026-12-05: 初回登録
