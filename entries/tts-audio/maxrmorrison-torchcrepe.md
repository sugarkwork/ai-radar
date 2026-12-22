---
name: "torchcrepe"
genre: "tts-audio"
url: "https://github.com/maxrmorrison/torchcrepe"
repo: "maxrmorrison/torchcrepe"
license: "MIT"
stars: 528
language: "Python"
created: "2020-06-03"
updated: "2025-05-16"
forks: 83
open_issues: 6
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3328
archived: false
flags: ["unverified"]
risk_notes: "投稿ではハミングからのピッチ抽出を挙げているが、添付READMEが具体例として示す周波数範囲は音声向け。ハミングでの精度・実用性は確認できていない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135089419841396938"]
fetched_at: "2026-12-22T00:06:46.817348+00:00"
---

# torchcrepe

## 出来ること

- 公式READMEによると、音声からピッチと周期性を計算できる。モデル容量はtinyまたはfullを選択でき、デコード方式はViterbi（既定）、weighted_argmax、argmaxから指定できる。周期性の取得にはreturn_periodicity=Trueを使う。音声ファイルからの予測、ピッチや周期性のファイル出力、ピッチ埋め込みの計算にも対応する。

## 目的・背景

- READMEはPyTorchによるCREPEピッチトラッカーの実装と説明し、提供モデル重みはCREPEのtiny/fullモデルをMMdnnで変換して得たとしている。投稿者はハミングからピッチを抽出する用途を紹介しているが、その用途での精度や実用性は未確認。

## 依存関係

- READMEはPyTorchのインストールを案内し、torchcrepeはpip install torchcrepeで導入する手順を示している。

## 実行条件

- READMEのPython例では音声、サンプルレート、hop_length、fmin/fmax、モデル容量、device、batch_sizeを指定してtorchcrepe.predictを呼び出す。GPU例はdevice='cuda:0'。CLIはpython -m torchcrepeで実行し、音声・出力ファイル、モデル、デコーダー、GPUなどを指定できる。GPUの有無に応じた要件や詳細な対応OSはREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PyTorchを公式案内に従ってインストールし、pip install torchcrepeで導入する。READMEの例ではtorchcrepe.load.audio(...)で音声とsrを読み込み、hop_length=int(sr/200.)、fmin=50、fmax=550、model='tiny'を設定してtorchcrepe.predict(audio, sr, hop_length, fmin, fmax, model, device='cuda:0')を呼び出す。GPUメモリに合わせてbatch_sizeを調整する。これらはREADME掲載手順であり、ここでは実機での動作・再現性を検証していない。

## 変更履歴

- 2026-12-22: 初回登録
