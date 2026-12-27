---
name: "aseprite-live"
genre: "mcp-server"
url: "https://github.com/N7z/aseprite-live"
repo: "N7z/aseprite-live"
license: "AGPL-3.0"
stars: 23
language: "HTML"
created: "2026-10-21"
updated: "2026-11-22"
forks: 5
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 9
size_kb: 173
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131720732056908158"]
fetched_at: "2026-12-27T09:51:19.798771+00:00"
---

# aseprite-live

## 出来ること

- 保存ごとのスプライト履歴をブラウザーで確認し、タイムラインから移動・再生できます。アニメーションはタグごとに保存されたフレーム時間でプレビューでき、フレーム一覧、ズーム、ピクセルグリッドも利用できます。任意のMCPプロキシモードでは、各ステップに起因したツール呼び出しを表示します。

## 目的・背景

- READMEによると、Aseprite MCPサーバーを使うエージェントはツール呼び出しごとに`.aseprite`ファイルを保存しますが、Asepriteアプリはディスク上で変更されたファイルを再読み込みしません。このツールはフォルダーを監視して保存時に描画し、版ごとの履歴をブラウザーで確認できるようにします。

## 依存関係

- Python 3.12以降、uv、Asepriteが必要です。READMEではPython標準ライブラリーのみで追加依存関係やビルド手順はないとしています。MCPプロキシモードでは、別途MCPサーバーを起動するコマンドを指定します。

## 実行条件

- README記載の対応条件はPython 3.12以降とAsepriteです。Asepriteの実行ファイルがPATHにない場合は`ASEPRITE_PATH`または`--aseprite`で指定します。ビューアーは既定で`127.0.0.1`のみで待ち受けます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例は、リポジトリをcloneし、必要なら`ASEPRITE_PATH`を設定してから、`aseprite-live`または`aseprite-live ~/art`を実行する手順です。表示されたURLをブラウザーで開きます。MCP連携では`aseprite-live proxy --watch DIR --port N -- <MCPサーバー起動コマンド>`の形式で起動します。

## 変更履歴

- 2026-12-27: 初回登録
