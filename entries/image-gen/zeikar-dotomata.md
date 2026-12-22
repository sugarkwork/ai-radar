---
name: "dotomata"
genre: "image-gen"
url: "https://github.com/zeikar/dotomata"
repo: "zeikar/dotomata"
license: "MIT"
language: "Python"
stars: 24
forks: 3
open_issues: 0
size_kb: 18187
created: "2026-11-23"
updated: "2026-12-20"
archived: false
commits_30d: 49
commits_90d: 49
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/Maxdkhye/status/2134200349485420594"]
fetched_at: "2026-12-22T10:02:26.853550+00:00"
---

# dotomata

## 出来ること

- 公式READMEによると、キャラクターの立ち絵から、部品分割とリグを使って待機・攻撃・被弾・倒れなどのアニメーションを組み立て、透明PNGのスプライトシート、マスク、モーションJSONを出力する。READMEは、各フレームの高さ・足元・色数・透明度・セル境界・アクションごとのフレーム数を検査し、`dotomata verify`で出力を再構築してピクセル単位で比較すると説明している。これらはREADMEに記載された機能説明であり、独立した実機検証結果ではない。

## 目的・背景

- READMEでは、AIに全アニメーションフレームを描かせるのではなく、1枚の立ち絵から部品とモーションテンプレートを使ってフレームを組み立てる方式を説明している。生成物の再構築・検査と、生成画像や承認判断の記録もREADMEに記載されている。

## 依存関係

- READMEによると、`uv`が必要で、初回に固定バージョンのPython 3.12、Pillow、NumPyを導入する。新しい画像を生成する場合はCodexの画像生成機能が必要。Claude Codeプラグインおよび単体CLIは、ログイン済みのCodex CLIを通じて画像生成を実行すると説明されている。

## 実行条件

- READMEには、単体CLIの導入方法として`uv tool install dotomata`が記載されている。プロジェクト内で初期化する場合は`dotomata init`（`uvx`利用時は`uvx dotomata init`）を実行し、キャラクター設定後に`generate`、`reduce`、`checkpoint`、`convert`、`fix`、`parts`、`assemble`、`build`、`verify`の順で進める手順が案内されている。変換・ビルド・検証は依存関係の導入後オフラインで動作するとREADMEは説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の単体CLI手順: `uv tool install dotomata`、`dotomata init`を実行し、生成された設定にキャラクター情報を記述する。その後、`dotomata assemble knight`、`dotomata build knight`、`dotomata verify knight`を実行する。新規画像の生成から進める手順では、READMEが案内する`generate`から`verify`までの各工程に従う。

## 変更履歴

- 2026-12-22: 初回登録
