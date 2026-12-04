---
name: "PixelCraft"
genre: "other"
url: "https://github.com/asad-albadi/PixelCraft"
repo: "asad-albadi/PixelCraft"
stars: 27
forks: 1
open_issues: 2
size_kb: 27629
language: "Rust"
created: "2026-11-02"
updated: "2026-12-01"
archived: false
license: "MIT"
commits_30d: 53
commits_90d: 53
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2120421268046422237"]
fetched_at: "2026-12-01T23:16:16.864741+00:00"
---

# PixelCraft

## 出来ること

- ピクセル単位の描画、塗りつぶし、図形、選択、レイヤーやグループの編集、アニメーションのプレビューやループ再生、タイルを使った作画に対応するとREADMEは説明しています。デスクトップとAndroidでRust製の編集エンジンを共有するとしています。

## 目的・背景

- デスクトップとAndroidで使える、オープンソースのピクセルアート・スプライト・アニメーション編集アプリとして紹介されています。READMEによれば、当初CraftAnythingで作成され、その後独立して開発されています。

## 依存関係

- Linuxのソースビルドには、グラフィックス／ウィンドウシステム関連およびWebPの開発ライブラリが必要とREADMEに記載されています。LinuxのDebianパッケージは宣言済みの実行時依存関係をaptが処理すると説明されています。

## 実行条件

- READMEによると、AndroidはAndroid 7.0以降の64-bit ARMまたはx86端末が対象です。Linux AppImageはx86-64、glibc 2.35以降（Ubuntu 22.04以降）、GUI環境、動作するOpenGLドライバーを対象としています。Windowsは将来のリリース向けインストーラーの説明があり、現時点での配布状況はREADMEの記載からは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- AndroidはGoogle PlayまたはGitHub Releasesから入手できます。LinuxではGitHub ReleasesからAppImageを取得し、実行権限を付けて起動します。ソースからビルドする場合はリポジトリ直下でRust 1.95とCargoを使います。

## 変更履歴

- 2026-12-04: 初回登録
