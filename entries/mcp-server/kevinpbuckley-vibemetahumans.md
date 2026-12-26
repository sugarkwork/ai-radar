---
name: "VibeMetaHumans"
genre: "mcp-server"
url: "https://github.com/kevinpbuckley/VibeMetaHumans"
repo: "kevinpbuckley/VibeMetaHumans"
license: "MIT"
language: "C++"
stars: 28
forks: 4
open_issues: 4
size_kb: 388
created: "2026-10-04"
updated: "2026-12-01"
archived: false
commits_30d: 0
commits_90d: 9
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132264312890659011"]
fetched_at: "2026-12-26T21:30:04.214679+00:00"
---

# VibeMetaHumans

## 出来ること

- READMEによると、Unreal Editor内でMetaHumanを作成・編集し、体型、肌色、目、メイク、顔のランドマーク、髪や衣装などを設定できる。カスタムメッシュの取り込み、FBXの入出力、ウェブカメラ・DSLR動画やiPhoneのLive Link Faceの映像、音声からの顔アニメーション作成、リアルタイム顔キャプチャも記載されている。MCP経由のツールとEditor Pythonからの呼び出しを提供すると説明されている。いずれもREADME記載の機能で、独立した動作確認はしていない。

## 目的・背景

- MetaHuman関連のEditor操作をMCPエージェントやEditor Pythonから実行するためのUnreal Engineプラグイン。READMEでは、Unreal 5.8のネイティブToolsetRegistryとModelContextProtocolサーバーに接続し、別サーバーやAPIキーを使わないと説明されている。

## 依存関係

- READMEの導入手順では、Unreal MCPとToolset Registry、およびMetaHuman Creator、MetaHuman Animator、MetaHumanSDK、MetaHumanCoreTech、MetaHumanLiveLink、LiveLink、Takes、CaptureManagerEditorを有効にする。MetaHuman Creatorのプリセット、テクスチャ合成、衣装ライブラリにはEpic Games Launcherから「MetaHuman Creator Core Data」の追加インストールが必要と記載されている。オートリグと高解像度テクスチャのクラウド処理には、MetaHumanサービスへサインインしたEpicアカウントが必要とされる。

## 実行条件

- READMEの対象環境はUnreal Engine 5.8。リポジトリをプロジェクトのPlugins/VibeMetaHumansへ配置し、uprojectで有効化してEditorターゲットをビルドする手順が記載されている。プラグインはEnabledByDefault: false。OS要件は提示されたREADMEの記載から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、Unreal MCPを有効にしてEditor PreferencesでModel Context ProtocolのAuto Start Serverをオンにし、MetaHuman関連プラグインを有効化する。次にリポジトリをプロジェクトのPlugins/VibeMetaHumansへ配置し、uprojectで有効化してEditorターゲットをビルドする。EditorコンソールでVibeMetaHumans.ListToolsetsを実行し、Pythonからunreal.MetaHumanSetupService.get_status()を呼び出して確認する例がある。READMEには、Pythonでのキャラクター作成・設定や、動画を取り込んでPerformanceを処理しAnimSequenceを書き出す例も掲載されている。

## 変更履歴

- 2026-12-26: 初回登録
