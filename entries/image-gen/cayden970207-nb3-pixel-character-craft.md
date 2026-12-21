---
name: "Nano Banana 3 Pixel Character Craft V3"
genre: "image-gen"
url: "https://github.com/cayden970207/nb3-pixel-character-craft"
repo: "cayden970207/nb3-pixel-character-craft"
stars: 1300
forks: 147
open_issues: 3
size_kb: 19033
language: "Python"
created: "2026-12-13"
updated: "2026-12-18"
archived: false
license: "unknown"
commits_30d: 11
commits_90d: 11
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134607494043324784"]
fetched_at: "2026-12-21T00:33:30.754856+00:00"
---

# Nano Banana 3 Pixel Character Craft V3

## 出来ること

- READMEによると、8方向の人型・四足キャラクターや横スクロール用素材を扱う。スタイルスターター、2ボーンIKマネキン、画像抽出、安定化、スプライトシート組み立て用CLIを収録。作者は5方向を生成し、残り3方向を反転して補う方式を説明している。実用性・再現性は未確認。

## 目的・背景

- ゲーム用スプライトの方向や動作を揃えるため、手続き生成したマネキンを画像生成の下敷きに使う構成。Godot 4、Unity、Phaser 3、RPG Maker向けのインポート資料を収録するとREADMEは説明する。

## 依存関係

- Python CLIの実行例ではuv、Pillow、NumPyを使用。画像生成工程にはNano Banana 3を使用する構成。ツールはREADME上MIT、スターターとマネキンはCC0-1.0と記載されている。

## 実行条件

- ローカルブラウザー用のviewer/index.htmlを収録。CLIのOS要件、Pythonの最低バージョン、NB3の利用料金・認証条件は取得済みREADMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. starters/から対象のスタイルを選ぶ。2. NB3でキャラクターをスタイル変換し、対応するマネキンに合わせる。3. 四足素材ではextract_nb3_strip.pyに--archetype quad_pet_64を指定して抽出する。4. assemble_sheet.pyで反転方向を補完し、シートを組み立てる。詳細手順はSKILL.mdとreferences/を参照。手順はREADME記載に基づき、実行未確認。

## 変更履歴

- 2026-12-21: 初回登録
