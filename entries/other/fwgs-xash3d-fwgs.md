---
name: "Xash3D FWGS Engine"
genre: "other"
url: "https://github.com/FWGS/xash3d-fwgs"
repo: "FWGS/xash3d-fwgs"
license: "unknown"
stars: 3043
language: "C"
created: "2018-04-02"
updated: "2026-12-25"
forks: 604
open_issues: 427
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 50758
archived: false
flags: ["unverified"]
risk_notes: "GitHub API上のライセンス情報はunknown。READMEの取得済み内容だけではライセンス条件を確定できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2123733098898833488"]
fetched_at: "2026-12-25T19:26:37.636378+00:00"
---

# Xash3D FWGS Engine

## 出来ること

- Half-Life Engineとの互換性を目指すゲームエンジン。READMEではWindows、Linux、BSD、Androidなどへの対応、OpenGL・GLES・ソフトウェアレンダラー、GoldSrcプロトコル、専用サーバー、ボイスチャット、ゲームパッドやタッチ操作を挙げている。

## 目的・背景

- Half-Life Engineとの互換性を提供・拡張し、ゲーム開発者になじみのあるワークフローを提供することを目指す。READMEは、Unkle Mikeによる元のXash3D Engineの改変フォークと説明している。

## 依存関係

- READMEのビルド手順ではWafを使用。OS別に開発ツールやSDLなどを要求し、AndroidではAndroid Studioまたはコマンドラインツール、Python、Git、Ninja、CMakeを挙げている。

## 実行条件

- バイナリを配置し、Half-Lifeから取得したvalveディレクトリを同じ場所にコピーして実行する手順が記載されている。AndroidではAPKをインストールし、内部ストレージのxashフォルダにvalveディレクトリを置く。READMEは、合法的に取得した製品での利用を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの導入手順: 公式のtestingビルドを入手するかソースからビルドし、エンジンのバイナリを配置する。Half-Lifeのvalveディレクトリをコピーして、xash3d.exeまたはAppImageを起動する。ビルドする場合は、サブモジュールを含めてリポジトリを取得し、環境に応じてWafでconfigure、build、installを実行する。

## 変更履歴

- 2026-12-25: 初回登録
