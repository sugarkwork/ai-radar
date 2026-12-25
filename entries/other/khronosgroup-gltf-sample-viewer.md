---
name: "glTF Sample Viewer"
genre: "other"
url: "https://github.com/KhronosGroup/glTF-Sample-Viewer"
repo: "KhronosGroup/glTF-Sample-Viewer"
license: "Apache-2.0"
stars: 1502
language: "JavaScript"
created: "2017-05-31"
updated: "2026-12-20"
forks: 268
open_issues: 14
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 903469
archived: false
flags: ["unverified"]
risk_notes: "添付READMEのSetup節は途中で切れているため、ローカル構築手順と依存パッケージの詳細は不明。WebGL 2.0ではfloat64のメッシュ属性とスキンは非対応と記載されている。元投稿のBlender実験は本ビューアの操作手順ではない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Maxdkhye/status/2133573233098047495"]
fetched_at: "2026-12-25T04:01:41.400843+00:00"
---

# glTF Sample Viewer

## 出来ること

- glTF 2.0/2.1を表示し、材質バリアント、照明、トーンマッピングを切り替えられる。独自のglTF/glbとHDRをドラッグ＆ドロップで読み込み、検証エラーやデバッグチャンネルを確認できる。

## 目的・背景

- glTFアセットの表示や材質設定の確認に使うKhronos公式Webビューア。材質関連では透過、クリアコート、異方性、発光強度などの拡張をサポートするとREADMEに記載されている。

## 依存関係

- 描画にはWebGL 2.0を使用。ローカル構築に必要なパッケージの詳細は添付READMEからは確認できない。

## 実行条件

- WebGL 2.0を使用するWebアプリ。[公開ビューア](https://github.khronos.org/glTF-Sample-Viewer-Release/)が案内されている。対応ブラウザの最低バージョンは添付範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公開ビューアを開き、一覧からモデルを選ぶか、glTF/glbファイルをドロップする。必要なら.hdrパノラマをドロップして環境マップを変更し、UIで材質バリアントや照明を切り替える。URLのmodel=URL_to_fileでもモデルを指定できる。

## 変更履歴

- 2026-12-25: 初回登録
