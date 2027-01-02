---
name: "spritefx"
genre: "image-gen"
url: "https://github.com/HoangLong256/spritefx"
repo: "HoangLong256/spritefx"
license: "MIT"
stars: 46
language: "Python"
created: "2026-10-29"
updated: "2026-11-03"
forks: 5
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 3713
archived: false
flags: ["unverified"]
risk_notes: "投稿文はGodot・Unity・GameMaker向けと述べているが、READMEには各エンジンとの個別対応や連携手順の記載がない。出力形式がエンジンで利用できるというREADMEの説明を超えて、個別対応を確認できていない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2126647302739677278"]
fetched_at: "2027-01-02T12:14:28.729987+00:00"
---

# spritefx

## 出来ること

- JSON仕様から、爆発・斬撃・煙・炎・水・魔法などのピクセルアートVFXを生成し、スプライトシートとタイミング・タグ・イベント・アンカーを含むJSONを出力する。READMEは全ピクセルをパレット色に限定し、ソフトアルファを使わないこと、フレームごとの22項目のチェックを挙げている。

## 目的・背景

- READMEは、一般的なプロシージャルエフェクトに見られるソフトアルファや色数の多さなどを避け、ピクセルアーティストの作法を意識したエフェクトを生成・監査する目的を説明している。これらはREADMEの説明であり、独立した品質評価ではない。

## 依存関係

- README記載の依存関係はnumpy、Pillow、jsonschema。Claude Code skill利用時もPython 3.11以上が必要とされる。

## 実行条件

- Python 3.11以上。READMEにはGPUやゲームエンジンは不要とある。実行例はPython仮想環境を作成し、`pip install -e ".[test]"` の後にCLIでビルドする手順。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、`python3.11 -m venv .venv` と `.venv/bin/pip install -e ".[test]"` を実行する。続けて `.venv/bin/python -m fx build examples/explosion.json --out out` を実行すると、README記載の出力先にレビュー用GIFとスプライトシートが生成される。Claude Codeで使う場合はskillをcloneして導入し、自然言語でエフェクトを依頼する手順もREADMEに記載されている。

## 変更履歴

- 2027-01-02: 初回登録
