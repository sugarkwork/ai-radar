---
name: "DeepBump"
genre: "3d-motion"
url: "https://github.com/HugoTini/DeepBump"
repo: "HugoTini/DeepBump"
license: "GPL-3.0"
stars: 1457
language: "Python"
created: "2020-05-17"
updated: "2025-03-17"
forks: 67
open_issues: 29
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 40594
archived: false
flags: ["unverified"]
risk_notes: "依存関係の導入にはインターネット接続が必要とREADMEに記載。対応するBlender版、OS、各機能の実用性・再現性はREADMEで確認できない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2138230114659778810"]
fetched_at: "2026-12-31T20:42:46.124344+00:00"
---

# DeepBump

## 出来ること

- 単一画像から機械学習を用いて法線マップと高さマップを生成するBlenderアドオン。Shader Editorでカラー画像ノードを選んで法線マップ生成やアップスケール、生成した法線マップノードを選んで高さマップまたは曲率マップを生成する手順がREADMEに記載されている。

## 目的・背景

- BlenderのShader Editor内で画像からマップを生成するためのツール。学習コードは現在公開されていないとREADMEに記載。

## 依存関係

- アドオン設定から依存関係をインストールする。READMEによると、この操作にはインターネット接続が必要。

## 実行条件

- BlenderのPreferencesからZIPをインストールしてアドオンを有効化し、Shader EditorのサイドバーにあるDeepBumpタブを使用する。対応Blender版とOSはREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式ReleasesからZIPを取得し、BlenderのEdit → Preferences → Add-ons → Install from diskでインストールして有効化。アドオン設定のInstall dependenciesを実行後、Shader EditorのサイドバーにあるDeepBumpタブから操作する。

## 変更履歴

- 2026-12-31: 初回登録
