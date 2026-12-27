---
name: "Anime Face SDF Baker"
genre: "3d-motion"
url: "https://github.com/Timeless0720/Anime-Face-SDF-Baker"
repo: "Timeless0720/Anime-Face-SDF-Baker"
license: "unknown"
stars: 17
language: "Python"
created: "2026-12-24"
updated: "2026-12-26"
forks: 2
open_issues: 0
commits_30d: 34
commit_cadence: "daily"
commits_90d: 34
size_kb: 8085
archived: false
flags: ["unverified"]
risk_notes: "READMEの配布先リンクは別リポジトリ（Universal-Face-SDF）を指しています。対象リポジトリの配布物・リリース内容、素材ライセンス、対応条件の記載はREADMEから確認できません。README記載の機能・効果は作者の説明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2137156549089104006"]
fetched_at: "2026-12-27T13:09:21.202826+00:00"
---

# Anime Face SDF Baker

## 出来ること

- READMEによると、二次元キャラクターの顔影SDFを16-bitでベイクし、ビューポート上で目尻・鼻・下唇の影を調整し、512pxプレビューで確認できます。出力は、専用の`AnimeFaceSDF`ノードグループで使う2チャンネル形式と、外部トゥーンシェーダー等で使える単チャンネル灰度形式です。これらはREADMEに記載された機能説明です。

## 目的・背景

- 顔の向きや光源に応じた二次元キャラクターの顔影を調整・ベイクするBlender拡張としてREADMEで説明されています。

## 依存関係

- READMEは「外部依存なし」と記載し、バックグラウンドベイクにBlender内蔵PythonのNumPyエンジンを使うと説明しています。

## 実行条件

- READMEの記載はBlender 4.2〜5.3+対応です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: READMEのUI言語は中国語と英語の切替に対応。日本語UIの対応はREADMEに記載がありません。（出典: https://github.com/Timeless0720/Anime-Face-SDF-Baker）

## 最短手順

- README記載の手順：Releasesから`anime_face_sdf_baker-1.1.0.zip`を取得し、Blender 4.2以降ではZIPをウィンドウへドラッグして導入するか、編集→プリファレンス→アドオン→「ディスクからインストール」で選択します。3Dビューで`N`キーを押してFace SDFパネルを開き、「一键绑定头骨与太阳光」「一键烘焙」を実行します。影を調整する場合は「视口拖调」を使い、`P`で512pxプレビュー、`Enter`で本ベイクできます。配布ZIPの中身や対象リポジトリとの対応は未確認です。

## 変更履歴

- 2026-12-27: 初回登録
