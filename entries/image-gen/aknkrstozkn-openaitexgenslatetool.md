---
name: "OpenAITexGenSlateTool"
genre: "image-gen"
url: "https://github.com/aknkrstozkn/OpenAITexGenSlateTool"
flags: ["unverified"]
risk_notes: "READMEの料金・新規アカウント向けクレジットの記述は執筆時点の情報。現在の料金・クレジット提供状況およびAPI互換性は不明。"
repo: "aknkrstozkn/OpenAITexGenSlateTool"
stars: 7
forks: 3
open_issues: 0
size_kb: 1277
language: "C++"
created: "2023-07-23"
updated: "2023-07-26"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2133336381699006595"]
fetched_at: "2026-12-25T09:01:28.211530+00:00"
---

# OpenAITexGenSlateTool

## 出来ること

- READMEによると、Unreal Engine 5のLevel EditorからDALL·Eを利用してテクスチャを生成できる。サイズ、名前、保存先を指定でき、成功時は選択したフォルダーに生成結果が表示される。失敗時はOutput Logで詳細を確認できる。

## 目的・背景

- Slate UIを使い、Unreal Editor内で画像生成からテクスチャの保存まで操作するためのプラグイン。

## 依存関係

- READMEではUnreal Engine 5、Slate UI、OpenAI DALL·E APIの利用を説明している。APIキーの設定が必要。

## 実行条件

- UE5プロジェクトにプラグインを配置し、Project SettingsのEngine欄にOpenAI APIキーを設定する。必要に応じてプロジェクトファイルを生成する。具体的なUE5のマイナーバージョンとOSはREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. プラグインをUEのPluginsフォルダーに配置し、必要ならプロジェクトファイルを生成する。
2. OpenAI APIキーを用意し、Project SettingsのEngine欄に入力する。
3. Level EditorのツールバーからTexture Generatorを開く。
4. サイズ、名前、保存先、生成内容を入力し、Generateを押す。
5. 通知を確認し、成功時は保存先、失敗時はOutput Logを見る。

## 変更履歴

- 2026-12-25: 初回登録
