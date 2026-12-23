---
name: "LiteCa"
genre: "image-gen"
url: "https://github.com/samynhn/LiteCa"
repo: "samynhn/LiteCa"
license: "Apache-2.0"
stars: 97
language: "Python"
created: "2026-12-03"
updated: "2026-12-18"
forks: 8
open_issues: 5
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 71031
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/crazyMLguy/status/2135487366995611751"]
fetched_at: "2026-12-22T23:53:53.227144+00:00"
---

# LiteCa

## 出来ること

- READMEでは、LiteCaを拡散モデル向けの学習不要・組み込み可能な特徴キャッシュ方式と説明している。AdaLNゲートの低ランクな時間構造を利用し、残差キャッシュとゲート重み付き特徴キャッシュを保持する。作者の説明では、画像・動画の実験で、モジュール単位のキャッシュと比べて特徴キャッシュのメモリを90〜99%削減し、Test-Time Correction（TTC）により生成品質が両方式を上回る場合がある。これらはREADMEに記載された説明であり、独立実測として確認したものではない。単体・バッチ実行ではFLUX.1-dev、Qwen-Image-2512、Wan 2.1 T2V、HunyuanVideo 1.0に対応すると記載。MiniMax-H3はModular Diffusers、ComfyUIノードはEuler・CFG 1のネイティブFLUX.1を対象とする。

## 目的・背景

- 拡散モデルの推論で、モジュール単位のキャッシュが使うメモリを抑えながら特徴を再利用することを目的とする。READMEは、キャッシュ容量をrankで調整でき、TTCが全計算ステップで重みを合わせて後続のスキップステップに適用すると説明している。

## 依存関係

- READMEのクイックスタートでは `python -m pip install -e '.[diffusers,presets]'` を案内しており、Diffusersとプリセット用依存関係を追加すると説明している。

## 実行条件

- クイックスタート例はCUDA上のFLUX.1-devを対象とし、Hugging Face上のチェックポイントへのアクセスが必要。Diffusers API例では、利用者がFLUX.1-devのパイプラインを `pipe` に設定する。READMEに記載された単体・バッチランナーの対応モデルやComfyUIの条件は「出来ること」を参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをローカルにチェックアウトし、そのディレクトリで `python -m pip install -e '.[diffusers,presets]'` を実行する。続けて `python run.py --model flux --prompt 'A cute kitten in a cap labeled "LiteCa" with a vintage camera around its neck.' --output flux.png` を実行する。READMEは、この例がCUDAでFLUX.1-devを実行し、Hugging Faceのチェックポイントへのアクセスを必要とすると説明している。

## 変更履歴

- 2026-12-23: 初回登録
