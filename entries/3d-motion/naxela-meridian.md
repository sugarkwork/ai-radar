---
name: "Meridian"
genre: "3d-motion"
url: "https://github.com/Naxela/Meridian"
flags: ["unverified"]
risk_notes: "添付READMEではライセンスの名称・利用条件を確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "Naxela/Meridian"
stars: 24
forks: 1
open_issues: 1
size_kb: 12379
language: "Python"
created: "2026-03-16"
updated: "2026-06-08"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2123529246706741486"]
fetched_at: "2026-12-25T05:37:29.633828+00:00"
---

# Meridian

## 出来ること

- 作者によると、BlenderのシーンからGodotの.tscnを生成し、カメラ、照明、衝突形状、デカール、反射プローブ、GDScriptなどを配置できる。Principled BSDFの材質変換、ローカルソケットによる変換情報の同期、Godot経由のWindows・Web・Android向け出力も説明されている。

## 目的・背景

- Blenderで作成したレベルをGodotへ移す際のシーン構築や設定作業を省力化するためのアドオン。作者は空港エンジニアとしての業務から開発したと述べている。

## 依存関係

- READMEの要件はBlender 4.5以降、Godot 4.6。ライトマップ連携ではThe Lightmapperの最新版との統合が説明されている。

## 実行条件

- 対応OSはREADME上でWindows、macOS、Linux。アドオン設定でGodot実行ファイルの場所を指定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Blenderにアドオンをインストールし、設定でGodot実行ファイルを指定する。
2. Initialize Projectで保存先、プラットフォーム、レンダラーを選び、Initializeを実行する。
3. Blenderでシーンを作成し、衝突形状や必要なスクリプトを設定する。
4. Compileでメッシュ、シーン、材質を出力する。
5. PlayでGodotを起動して確認する。

## 変更履歴

- 2026-12-25: 初回登録
