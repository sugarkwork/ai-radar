---
name: "Procedural Alpine Lake"
genre: "3d-motion"
url: "https://github.com/Leonxlnx/procedural-alpine-lake"
repo: "Leonxlnx/procedural-alpine-lake"
license: "unknown"
stars: 73
language: "GLSL"
created: "2026-10-20"
updated: "2026-10-20"
forks: 16
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 7384
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとWindows 11とAMD Radeon 780Mで開発・テストされています。Windows/Linuxの他のOpenGL 4.3ドライバーは未テスト、macOSはOpenGL 4.1のため実行不可と記載されています。記載された処理時間・メモリ使用量などはREADME上の説明で、独立確認はしていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2134911006342058372"]
fetched_at: "2026-12-21T19:21:12.468223+00:00"
---

# Procedural Alpine Lake

## 出来ること

- READMEによると、PythonとGLSLで地形、森林、水、空、カメラ移動、映像の仕上げ、サウンドトラックを生成し、フレーム単位で映像を書き出します。レンダラーとサウンドトラックは外部のテクスチャ、メッシュ、HDRI、音声サンプルを読み込まないと説明されています。

## 目的・背景

- アルプスの湖と谷を舞台にした60秒の映像を、コードから生成するプロジェクトです。READMEは、参照写真を色・光・水・樹木・岩の視覚的な目標として使用し、コードからは読み込まないと説明しています。

## 依存関係

- READMEに記載された依存関係はPython 3.11以降、OpenGL 4.3対応GPU、PATH上のffmpegです。Pythonパッケージはrequirements.txtからインストールする手順が示されています。

## 実行条件

- READMEではWindows 11とAMD Radeon 780Mで開発・テストしたとしています。Windows/Linuxの他のOpenGL 4.3ドライバーは未テスト、macOSはOpenGL 4.1のみのため実行不可と記載されています。フル解像度の最終フレームではAMDドライバー上でコミットメモリが約17 GBに達するとの説明もあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで仮想環境を作成・有効化し、`pip install -r requirements.txt`を実行します。次に`python tools/bake_final.py`でワールドを一度ベイクし、必要なら`python film.py stills`または`python film.py preview`で確認します。最終映像は`python tools/render_final.py`でレンダリングします。READMEによると出力先は`out/alpine_lake_film.mp4`で、完了済みフレームをスキップして再開できます。

## 変更履歴

- 2026-12-22: 初回登録
