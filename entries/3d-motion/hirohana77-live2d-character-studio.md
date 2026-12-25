---
name: "Live2D Character Studio"
genre: "3d-motion"
url: "https://github.com/hirohana77/live2d-character-studio"
flags: ["unverified"]
risk_notes: "ライセンスと素材の商用利用・再配布条件は添付READMEでは確認できない。READMEの「4K」という表記に対し、記載された画像寸法は2720×1530。IoU 99.66%などの品質指標は作者の報告で、独立実測は未確認。 GitHub APIでライセンスを確認できていません。"
repo: "hirohana77/live2d-character-studio"
stars: 17
forks: 1
open_issues: 0
size_kb: 8898
language: "TypeScript"
created: "2026-12-11"
updated: "2026-12-11"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2133525119909892367"]
fetched_at: "2026-12-25T04:49:56.872160+00:00"
---

# Live2D Character Studio

## 出来ること

- 作者によると、単一のキャラクター原画とGoogle Flowによる分割素材を使い、27レイヤー・12グループのPSDとWebGL2 Studioを提供する。Studioでは頭部の2.5D視差、視線追従、瞬き、髪や編み髪のばね物理、表情プリセット、マイク入力による口形状の同期を扱う。PSDにはLive2D Cubism Editorでリグを作成するためのレイヤーが含まれると説明されている。

## 目的・背景

- 画像分割時の座標ずれ、透明境界の色かぶり、変形時の継ぎ目を処理し、キャラクター素材の編集とブラウザー上の動作確認を支援する。READMEでは距離変換による境界色処理、部位の重なり、Stencilによる虹彩のクリッピングを説明している。

## 依存関係

- Web Studioの起動にはnpmを使用する。READMEは描画エンジンを依存ライブラリなしのWebGL2実装と説明する。素材処理を再実行する場合はPython 3.10以上、Pillow、numpy、opencv-pythonが必要。

## 実行条件

- Web StudioはWebGL2を利用する。マイクによる口形状の同期にはWeb Audioを使用する。OS、Node.jsの最低バージョン、ブラウザーの対応バージョンはREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順に従い、git clone https://github.com/hirohana77/live2d-character-studio.git を実行し、ディレクトリに移動して npm install、npm run dev を実行する。Cubismで編集する場合は output/character_live2d.psd をCubism Editorに読み込み、メッシュとパラメータを設定して .moc3 を書き出す。素材を再処理する場合は npm run assets を実行し、README記載のコピー手順で public/assets に反映する。

## 変更履歴

- 2026-12-25: 初回登録
