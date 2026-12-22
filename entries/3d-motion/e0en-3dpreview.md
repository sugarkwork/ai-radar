---
name: "3DPreview"
genre: "3d-motion"
url: "https://github.com/e0en/3dpreview"
repo: "e0en/3dpreview"
license: "AGPL-3.0"
stars: 11
language: "G-code"
created: "2026-12-16"
updated: "2026-12-22"
forks: 0
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 16271
archived: false
flags: ["unverified"]
risk_notes: "色・仕上がりは近似で、混色表示はズームにより変化する場合がある。動画出力には互換性のあるブラウザーエンコーダーが必要。実機での表示品質・再現性は独立確認していない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134159290646905304"]
fetched_at: "2026-12-22T11:36:50.502304+00:00"
---

# 3DPreview

## 出来ること

- 公式READMEによると、STL・OBJ・STEP・3MFモデルの表示、G-code・BGCodeのレイヤーごとの確認（多色プリントを含む）、フィラメント色や仕上がり・照明の調整、PNG保存、ターンテーブル動画とレイヤー timelapse の記録に対応する。PNGは最大3840×2160で、透過背景を選べる。書き出しには透かしが入る。OrcaSlicerプラグインからは、G-codeを書き出さず最新のスライスをプレビューできるとREADMEに記載されている。

## 目的・背景

- FDMプリントをブラウザー上でレイヤーごとにプレビューし、ファイルを端末内に保持するツールとして説明されている。READMEは色や仕上がりを近似表示とし、上面からの表示では垂直方向に最大12層の押出をサンプルすると説明している。

## 依存関係

- ビルドにはNode.js 24、npm、stable RustとCargo、GNU tar、curlが必要。READMEではSTEP読み込みにocct-import-js、断面処理にManifoldを使用するとしている。

## 実行条件

- ブラウザー版はWebGPUでパスを描画する。G-code/BGCodeは最大1 GiB（デコード後データを含む）、その他のファイルは最大200 MiB。モデルは最大400万三角形で、3MF内の抽出モデルと設定は合計400 MiBまで。動画出力には互換性のあるブラウザーエンコーダーが必要。

対応言語: READMEが明記するUI切り替え言語は英語・韓国語。機能の入力・出力言語に関する説明は確認できない。（出典: https://github.com/e0en/3dpreview）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- OrcaSlicerで **Slice plate** をクリックし、**3DPreview** タブを開くと最新スライスをプレビューできる。READMEの案内では、Orca Cloud Plugin Hubから導入するか、Linux x64・Windows x64・macOS 12以降向けwheelを取得する。単色・多色プリントの詳細な導入例は公式リポジトリの `plugins/orcaslicer/README.md` に掲載されている。

## 変更履歴

- 2026-12-22: 初回登録
