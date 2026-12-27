---
name: "Jeeves"
genre: "model-serving"
url: "https://github.com/PostHog/jeeves"
repo: "PostHog/jeeves"
license: "MIT"
stars: 480
language: "Python"
created: "2026-09-29"
updated: "2026-12-02"
forks: 26
open_issues: 5
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 83
size_kb: 8116
archived: false
flags: ["unverified"]
risk_notes: "ベンチマーク値、速度、精度に関する記述はREADMEでの作者報告で、独立検証は未確認。記載された結果はREADME記載の評価条件と対象データに限られる。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2137179295038513288"]
fetched_at: "2026-12-27T17:01:33.225468+00:00"
---

# Jeeves

## 出来ること

- READMEによると、Jev互換APIで yes/no（noul）、選択式（choice）、評価（score）の質問を扱い、確信度が低い場合に推論してから回答する分類モデル。推論サーバーを起動する手順も掲載されている。

## 目的・背景

- READMEでは、Jev系モデルの判断確率を使うパイプラインで精度が低い場合に推論モデルへフォールバックする課題に対し、不確かなときに推論するJev風モデルを学習したと説明している。性能比較はREADME記載の作者報告。

## 依存関係

- READMEのQuickstartはPython 3.12とCUDA GPUを要件として記載。Apple Siliconでの推論にも対応するとし、48 GB以上のメモリを推奨条件として挙げている。

## 実行条件

- README記載ではCUDAでbf16を利用でき、compute capability 8.9以上のGPUではFP8 linear layersも利用可能。推論はApple SiliconのMPSでも動作するとしている。Macでの起動例では重みがbf16で21 GB、既定キャッシュが追加で28 GBを使うと説明し、メモリ使用量を抑える例も示している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、まず `pip install -r requirements.txt` を実行し、`hf download PostHog/jeeves --local-dir jeeves-weights` で重みを取得する。その後、`python -m inference.serve --model jeeves-weights --drafter jeeves-weights/drafter_k4.safetensors --port 8009` でサーバーを起動する。MacではREADMEにある `--max-rows 4 --max-len 4096` を加えた例も掲載されている。

## 変更履歴

- 2026-12-27: 初回登録
