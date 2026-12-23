---
name: "snapgrid"
genre: "image-gen"
url: "https://github.com/RakTikoo/snapgrid"
repo: "RakTikoo/snapgrid"
license: "MIT"
stars: 0
language: "Python"
created: "2026-11-18"
updated: "2026-12-23"
forks: 0
open_issues: 3
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 20
size_kb: 272
archived: false
flags: ["unverified"]
risk_notes: "README記載の復元率は作者が用意した合成スプライトのテストスイート上の値です。独立した環境での再現性や実画像での効果は未確認です。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2135676792140882351"]
fetched_at: "2026-12-23T19:43:01.128172+00:00"
---

# snapgrid

## 出来ること

- 作者のREADMEでは、平滑化拡大、AI生成、ぼかし、JPEG劣化などで崩れたピクセルアートからグリッドを推定し、画像を整えてパレットを復元するツールと説明されています。スプライトシートやフレームフォルダーでは全体に共通するグリッドとパレットを推定します。グリッドを確信できない場合は処理を棄権し、出力を書き込まない仕様とされています。

## 目的・背景

- READMEによると、個別フレームごとに推定してグリッドがずれることを避けるため、シートやアニメーションの全フレームをまとめて扱います。README記載の合成スプライト36件のテスト結果は、グリッド完全復元34/36、棄権2/36、誤ったグリッドの出力0/36です。これは作者が説明するテスト条件内の結果で、独立検証ではありません。

## 依存関係

- README記載の依存関係は Pillow と NumPy です。機械学習を使わないCPU向けの古典的アルゴリズムと説明されています。

## 実行条件

- Python 3.10以上が必要とREADMEに記載されています。READMEには、処理データはローカルから外部へ送信されないとの説明があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、`pip install snapgrid` で導入します。単一画像は `snapgrid fix damaged.png --out fixed.png`、シートは `snapgrid sheet sheet.png --rows 2 --cols 4 --out fixed_frames/`、フレームのフォルダーは `snapgrid sheet frames_folder/ --out fixed_frames/` で処理します。実行ごとに復元画像と `.palette.gpl`、`.palette.json` のパレットファイルを出力するとREADMEにあります。グリッドが見つからず棄権した場合は終了コード3で、何も書き込まない仕様です。

## 変更履歴

- 2026-12-23: 初回登録
