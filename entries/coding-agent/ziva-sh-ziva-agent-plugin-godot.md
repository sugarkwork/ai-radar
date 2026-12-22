---
name: "Ziva"
genre: "coding-agent"
url: "https://github.com/ziva-sh/ziva-agent-plugin-godot"
license: "unknown"
flags: ["unverified"]
risk_notes: "機能と効果は配布者の説明に基づく。リポジトリはコンパイル済み配布物と公開Issue用で、ソースコードは含まれない。Pro・Ultra限定機能がある。 GitHub APIでライセンスを確認できていません。"
repo: "ziva-sh/ziva-agent-plugin-godot"
stars: 47
forks: 8
open_issues: 3
size_kb: 126
language: "unknown"
created: "2025-10-03"
updated: "2026-12-20"
archived: false
commits_30d: 12
commits_90d: 23
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134884068504354845"]
fetched_at: "2026-12-21T07:21:13.941755+00:00"
---

# Ziva

## 出来ること

- 作者によると、GodotのZivaパネルから依頼し、シーン、GDScript・C#、ノード、シグナル、リソースなどを編集できる。シーン実行時の入力、スクリーンショット、コンソール出力の確認にも対応する。自律的な目標付きプレイテストと並列実行はPro・Ultra限定。ローカルMCPサーバーからもシーン操作や実行が可能とされる。

## 目的・背景

- 既存のGodotプロジェクトで機能追加、エラー修正、UI作成、レベル編集などを行うためのエディター内AIエージェント。Zivash Inc.の独自プロプライエタリ製品。

## 依存関係

- Godot 4.2以降。C#利用時はGodot .NET版と.NET SDKが必要。AI機能にはインターネット接続とZivaへのサインインが必要。モデル接続先としてZiva、OpenRouter、Ollama、LM Studioなどが案内されている。

## 実行条件

- Windows x64/ARM64、macOS 13以降のUniversal版、Linux x64/ARM64。AndroidはAndroid 10以降の64ビット端末とGodot Androidエディターが必要。AndroidではParallel mode、Playtest Agent、Web共有ビルド、Devlog動画に非対応。MCP利用時はGodotを開き、Zivaにサインインする必要があり、ヘッドレス・CIモードはない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Godotで対象プロジェクトを閉じる。2. 公式Releasesから対象OSのZIPを取得して展開する。3. `addons/ziva_agent` をプロジェクトの `addons` にコピーし、`addons/ziva_agent/ziva_agent.gdextension` の存在を確認する。4. プロジェクトを再度開き、Zivaパネルでサインインする。5. パネルに作業を依頼する。初回のバージョン起動時には約70～200 MBのツール取得があるとREADMEに記載されている。

## 変更履歴

- 2026-12-22: 初回登録
