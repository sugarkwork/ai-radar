---
name: "alkove-timbre-1"
genre: "other"
url: "https://huggingface.co/alkove-ai/alkove-timbre-1"
model: "alkove-ai/alkove-timbre-1"
license: "apache-2.0"
downloads: 42804
likes: 8
created: "2026-11-21"
updated: "2026-11-30"
flags: []
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2125561477012546006"]
fetched_at: "2026-12-28T23:12:39Z"
---

# alkove-timbre-1

## 出来ること

- 16 kHzモノラル音声の窓から192個の値を持つ単位ノルムのベクトルを出力する。モデルカードでは、`id`ベクトル同士の内積で同じ話者かを比較し、複数窓の`id`を平均・正規化して話者の声紋を登録する方法を説明している。`embedding`と`id`はこの版では同じベクトル。

## 目的・背景

- Alkoveのオンデバイス音声SDK向けの声紋モデル。モデルカードは、話者照合や、Alkove Focusに声紋を渡して対象話者の音声を扱う用途を説明している。カード掲載のベンチマーク値は作者による測定として記載されており、独立した評価結果ではない。

## 収録ファイル

- モデル本体`alkove-timbre-1.alk`（4-bitおよびint8重み、0.97 MB）、入出力とサイズ・SHA-256を含む`alkove-timbre-1.json`、`size-quality.png`、`LICENSE`、`NOTICE`。

## 実行条件

- Alkove engineを使用。入力はfloat32 `[1, samples]`、16 kHzモノラル、値域-1〜1、1,400〜32,000サンプル（88 ms〜2秒）、推奨窓長1.5秒。モデルカードの例ではPythonの`alkove`パッケージから読み込む方法と、Rustの`alkove-engine`から`.alk`ファイルを読み込む方法を示す。カードはネイティブおよびWebAssemblyでの実行を説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Pythonでは`pip install alkove`の後、`import alkove`、`models = alkove.Models.load(["timbre"])`で読み込む。Rustではモデルファイルを読み込み、`Session`に音声窓を渡して実行し、`id`出力を取得する。詳細な入力形状と窓長はモデルカードを参照。

## 変更履歴

- 2026-12-28: 初回登録
