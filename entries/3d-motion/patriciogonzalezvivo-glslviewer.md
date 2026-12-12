---
name: "glslViewer"
genre: "3d-motion"
url: "https://github.com/patriciogonzalezvivo/glslViewer"
repo: "patriciogonzalezvivo/glslViewer"
license: "BSD-3-Clause"
stars: 5369
language: "C++"
created: "2014-11-25"
updated: "2026-12-08"
forks: 377
open_issues: 69
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 20
size_kb: 254006
archived: false
flags: ["unverified"]
risk_notes: "元投稿の取得済み抜粋にはFable用スキルの紹介があり、glslViewerとの関連は確認できない。READMEの記載は公式説明であり、ここで実機動作を確認したものではない。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/0xclayo/status/2120854293003542658"]
fetched_at: "2026-12-12T09:46:37.835470+00:00"
---

# glslViewer

## 出来ること

- 公式READMEによると、glslViewerはUIなしで2D/3DのGLSLシェーダーを表示するコンソールベースのOpenGLサンドボックス。シェーダーの#include依存解決、PNG・BMP・JPG・TGA・HDR・GIF・MP4・MOVなどのテクスチャ読み込み、LST・PLY・OBJ・GLTFモデルの読み込み、ファイル変更時の再読み込み、ヘッドレス描画、画像およびPNG連番出力に対応すると説明されている。

## 目的・背景

- GLSLシェーダーの表示・操作や、他のツールとの連携に使うソフトウェア。READMEはPythonモジュール、標準入出力、OSCを通じたラッパーやUIの作成にも触れている。

## 依存関係

- READMEにはOpenGLサンドボックスと記載されている。具体的な依存パッケージ一覧は、このREADME抜粋では確認できない。

## 実行条件

- READMEにはLinux、macOS、Windows向けのコンパイル案内と、Emscripten WebAssembly向けの案内がリンクされている。詳細なOS要件や実行環境の条件は、添付README本文からは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは利用方法として、単一フラグメントシェーダーの読み込み、ジオメトリと頂点シェーダーの読み込み、モデルと既定PBRシェーダーの編集、テクスチャ読み込みの各手順をWikiに案内している。このREADME本文には実行コマンドの具体例は含まれていない。

## 変更履歴

- 2026-12-12: 初回登録
