---
name: "3DWorld"
genre: "other"
url: "https://github.com/fegennari/3DWorld"
repo: "fegennari/3DWorld"
license: "GPL-3.0"
stars: 1463
language: "C++"
created: "2018-04-08"
updated: "2026-12-17"
forks: 119
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 742772
archived: false
flags: ["unverified"]
risk_notes: "大容量モデルの一部はリポジトリに含まれず、参照するシーン設定が完全に動作しない場合があります。Linux向けビルドは実験的とされ、追加の調整が必要な場合があります。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/dextune/status/2121853203432284383"]
fetched_at: "2026-12-17T21:12:57.481243+00:00"
---

# 3DWorld

## 出来ること

- READMEでは、地形・植生・都市・建物の内外を含むプロシージャル生成、リアルタイム編集可能なボクセル地形、人物・車・動物のAI行動と経路探索、天候を伴う昼夜サイクルなどを機能として挙げています。FPS「smiley killer」などのゲームモードも含まれます。

## 目的・背景

- 作者は、UC BerkeleyのCS184グラフィックスコースを受講した2001年から開発しており、教育目的でGPLv3のもと公開していると説明しています。商用ツールとして作ったものではないとも述べています。

## 依存関係

- README記載の主な依存関係はOpenGL 4.5、freeglut、zlib、GLEW、GLMなどです。OpenAL、freealut、libpng、libtiff、Assimpは任意とされています。多くの依存ライブラリの簡易版がdependenciesディレクトリに含まれます。

## 実行条件

- README記載の環境はWindows 10/11またはLinux（gcc makefile）。WindowsではVisual Studio 2026 CommunityまたはProfessionalを使用し、OpenMP対応が必要とされています。比較的新しいNvidiaまたはAMD GPU、より大きなシーンにはシステムメモリ16GB以上とGPUメモリ8GB以上が目安です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsではREADME記載のVisual Studioプロジェクトを使い、必要な依存ライブラリを用意してビルドします。Linuxでは付属makefileを試し、詳細はREADME.linuxを参照します。起動時に設定ファイル名をコマンドラインで渡せます。未指定またはファイルが見つからない場合はdefaults.txtを読み、そこに記載された設定ファイルを使います。操作キーはreadme-keys.txtにも記載されています。

## 変更履歴

- 2026-12-17: 初回登録
