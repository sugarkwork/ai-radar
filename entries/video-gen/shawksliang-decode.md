---
name: "DECODE"
genre: "video-gen"
url: "https://github.com/shawksliang/DECODE"
repo: "shawksliang/DECODE"
license: "Apache-2.0"
stars: 73
language: "Python"
created: "2026-12-14"
updated: "2026-12-22"
forks: 9
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 1413
archived: false
flags: ["unverified"]
risk_notes: "学習コードとデータ処理コードは未公開です。DECODEアダプターはCC BY-NC-SA 4.0で、基盤モデルのライセンスにも従う必要があります。色ずれを約半減するとの数値は投稿者の説明で、独立した実測としては確認していません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Machinedelusion/status/2133005940555125200"]
fetched_at: "2026-12-26T06:59:44.647499+00:00"
---

# DECODE

## 出来ること

- Self ForcingおよびLongLiveを使った4ステップの自己回帰動画生成向けに、既存ジェネレーターへLoRAを追加して推論できます。READMEではWan2.1-T2V-1.3Bを基盤とする2つのジェネレーターを対象とし、4ステップサンプラーは変更しないと説明しています。

## 目的・背景

- 長い自己回帰生成で生じるドリフトを抑えるための自己蒸留フレームワークです。READMEの説明では、自然な内容変化とドリフトが混在して予測不能な内容まで回帰すると出力がぼやける問題に対し、データ面と学習面で予測不能な内容をドリフトから切り分けます。投稿者は長時間ロールアウトで色ずれをおよそ半減すると述べていますが、この効果は独立検証済みではありません。

## 依存関係

- Python 3.10、CUDA対応GPU、利用するCUDA版に対応したPyTorch 2.5以降が必要です。README記載の手順でrequirements.txtをインストールし、Wan2.1-T2V-1.3B、Self ForcingまたはLongLiveの基盤チェックポイント、および対応するDECODEアダプターを用意します。

## 実行条件

- 推論にはCUDA GPUと各チェックポイントが必要です。READMEではプロンプトを1行ずつ記したテキストファイルを入力し、`--seconds`で動画の長さを指定する手順を示しています。LongLiveでは`configs/inference_longlive.yaml`を使います。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従ってPython 3.10環境へCUDA対応PyTorch 2.5以降を導入し、リポジトリをcloneして`pip install -r requirements.txt`を実行します。続いてREADME記載の配布元からWan2.1-T2V-1.3B、Self ForcingまたはLongLiveの基盤チェックポイント、およびDECODEアダプターを`checkpoints/`以下へ配置します。Self Forcingの例は`python inference.py --config_path configs/inference_self_forcing.yaml --data_path example/MovieGenVideoBench_extended.txt --output_folder outputs/decode_self_forcing --seconds 240 --use_lmdb_pipeline --lmdb_cache_update_source generated --lmdb_use_relative_sink`です。

## 変更履歴

- 2026-12-26: 初回登録
