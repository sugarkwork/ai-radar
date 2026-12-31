---
name: "TalktoFit 3D Exercises"
genre: "3d-motion"
url: "https://github.com/cihataykas/talktofit-3d-exercises"
repo: "cihataykas/talktofit-3d-exercises"
license: "MIT"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿の「682 exercises」とREADMEの「684 exercises」が一致しない。掲載する件数はREADME記載の684種とした。 READMEの説明に基づく掲載で、独立した実機検証は未実施。作者は速度をエミュレーターでのみ測定したと記載。動作はキーポーズから計算され、速いリフトが柔らかく見えることや、身体が器具・床・自身に数センチめり込む場合があることも既知の制限として記載されている。元投稿は682種と述べるが、READMEは684種と記載。"
stars: 1727
forks: 317
open_issues: 21
size_kb: 190159
language: "Python"
created: "2026-12-23"
updated: "2026-12-29"
archived: false
commits_30d: 17
commits_90d: 17
commit_cadence: "weekly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/RoundtableSpace/status/2138398474542440697"]
fetched_at: "2026-12-31T05:18:08.220958+00:00"
---

# TalktoFit 3D Exercises

## 出来ること

- READMEによると、3Dエクササイズの動作を再生し、身体を回転させたり速度を落としたり、対象の筋肉を表示したり、正しいフォームとよくある誤りを切り替えたりできる。Web、iPhone、Android向けプレイヤーが用意されている。

## 目的・背景

- TalktoFit向けに作られた、動画やモーションキャプチャではなくコードで記述されたエクササイズ動作とプレイヤーのリポジトリ。READMEは684種、男性・女性モデルを掲載と説明している。

## 依存関係

- Webプレイヤーはthree.jsを使用。iPhone向けはRealityKit、Android向けはOpenGL ESを使用し、Android版は3Dライブラリ不要とREADMEに記載。

## 実行条件

- Web版の起動にはNode.js 22以降が必要で、README記載の手順は `npm install`、`npm run dev`。データファイルは約300 MB。iPhoneアプリ向けパッケージはiOS 18が必要。Android版はAndroid 12、OpenGL ES 3、Jetpack Composeを使用するアプリが条件。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Webで試す場合はREADMEの「Try it in your browser」から開く。自分のWebプロジェクトに組み込む場合は `web/src/player` をコピーし、three.jsを導入して `data` フォルダーをサーバーに置き、`ExercisePlayer` を読み込む。

## 変更履歴

- 2026-12-31: 初回登録
