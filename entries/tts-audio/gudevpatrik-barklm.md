---
name: "BarkLM"
genre: "tts-audio"
url: "https://github.com/GudevPatrik/BarkLM"
flags: ["unverified"]
risk_notes: "犬の意図推定は合成データによる工程確認のみ。実犬での有効性とクラウドモデルの性能は未確認。README記載の gpt-6.3-astra の提供状況・料金は添付資料では確認できない。"
repo: "GudevPatrik/BarkLM"
stars: 166
forks: 12
open_issues: 0
size_kb: 4474
language: "Jupyter Notebook"
created: "2026-12-19"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 7
commits_90d: 16
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2134828906406658460"]
fetched_at: "2026-12-21T07:26:57.602965+00:00"
---

# BarkLM

## 出来ること

- 作者によると、犬の鳴き声から音響特徴を抽出し、任意の顔情報を加えて8種類の意図と情動を推定し、人間向けの短文にする。鍵なし・オフライン・APIエラー時はBarkNet-Edgeの出力に戻る。

## 目的・背景

- 端末側の軽量モデルとクラウド推論を組み合わせる構成例。短文は推定結果の説明であり、犬の言語の逐語訳ではない。作者の合成データ試験では精度0.961、音声のみでは0.974（テスト77件、単一試行）。

## 依存関係

- READMEはPyTorch 2.x、端末向けONNX、クラウド利用時のOpenAI APIを記載。その他の依存パッケージの詳細は不明。

## 実行条件

- README記載のPythonは3.10～3.12。端末構成はRaspberry Pi 5。クラウド利用にはOPENAI_API_KEYとネットワークが必要。カメラは任意。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに合成データ生成例として `barklm synth --n 100` がある。処理例は `notebooks/01_walkthrough.ipynb` を参照。インストールから実行までの完全な手順は添付範囲では確認できない。

## 変更履歴

- 2026-12-22: 初回登録
