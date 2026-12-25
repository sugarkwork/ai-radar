---
name: "ImagineArt for Blender"
genre: "3d-motion"
url: "https://github.com/imagine-art/Imagine-Blender-Plugin"
repo: "imagine-art/Imagine-Blender-Plugin"
license: "GPL-3.0"
stars: 32
language: "Python"
created: "2026-12-22"
updated: "2026-12-24"
forks: 5
open_issues: 0
commits_30d: 47
commit_cadence: "daily"
commits_90d: 47
size_kb: 10327
archived: false
flags: ["unverified"]
risk_notes: "生成にはImagineArtアカウントが必要で、実行は選択した個人またはチーム組織のクレジットを消費するとREADMEに記載。空の生成には有料プランが必要との記載もある。機能と手順はREADMEの説明に基づくもので、実用・再現性は独立確認していない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2136431772699406690"]
fetched_at: "2026-12-25T13:07:53.483397+00:00"
---

# ImagineArt for Blender

## 出来ること

- READMEでは、Blender内からプロンプトや画像などを使って画像、動画、マテリアル、空、切り抜き、音声、3Dモデルを生成できると説明。生成結果はGenerationsギャラリーに保存され、メッシュへのテクスチャ適用、カメラへの参照画像設定、Shader Editor等へのドラッグ操作に対応するとしている。Studioでは現在のカメラ表示を画像生成に使い、シーンのアニメーションを参照動画として動画生成に送る手順も記載されている。これらはREADME記載の機能で、独立した動作確認はない。

## 目的・背景

- Blender内でImagineArtの生成機能を利用し、生成物をシーンに配置・管理するアドオン。MCPサーバーと組み合わせてAIアプリからBlenderを操作する用途もREADMEに記載されている。

## 依存関係

- Blender 4.2以降とImagineArtアカウントが必要。README記載のワンコマンド導入ではNode.js 20以降が必要。BlenderのPreferences > System > NetworkでAllow Online Accessを有効にする必要がある。

## 実行条件

- READMEはmacOS、Windows、Linuxに対応すると記載。ImagineArtにサインインし、生成費用を負担する組織を選択して利用する。生成はImagineArtクレジットを消費する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手動導入手順: 公式README記載のZIPを取得するかリポジトリからビルドし、BlenderのEdit > Preferences > Get ExtensionsからInstall from DiskでZIPを選ぶ。Allow Online Accessを有効にし、3D viewportでNキーを押してImagineArtタブを開く。AccountからImagineArtにサインインして組織を選び、プロンプトを入力してGenerateを実行する。

## 変更履歴

- 2026-12-25: 初回登録
