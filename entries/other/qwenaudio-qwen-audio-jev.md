---
name: "Qwen-Audio-Jev"
genre: "other"
url: "https://github.com/QwenAudio/Qwen-Audio-Jev"
repo: "QwenAudio/Qwen-Audio-Jev"
license: "MIT"
stars: 373
language: "Python"
created: "2026-11-29"
updated: "2026-12-23"
forks: 37
open_issues: 5
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 25154
archived: false
flags: ["unverified"]
risk_notes: "README記載のCPU実行結果・確率は作者側の報告で、独立した実機検証は未確認。確率は入力音声、質問、候補リストに依存するとREADMEに記載されている。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2136454592762163377"]
fetched_at: "2026-12-25T18:01:07.505599+00:00"
---

# Qwen-Audio-Jev

## 出来ること

- 音声と質問を入力し、候補選択（Choice）、音声間の話者一致確率（Noul）、録音品質の5段階評価（Score）などを返す音声判断モデル。READMEには、単一の推論で1〜2件の録音に関する質問へ回答するとある。Tinyは公開Hugging Face Spaceで試せるほか、ローカルCPU実行、GPU推論、FunASRによるファインチューニングの案内がある。

## 目的・背景

- READMEは、音声を文字起こししてから別の大規模モデルに渡す手順を経ず、音声・質問・候補を用いた判断を行う利用例を示している。音声識別、話者比較、録音品質評価などの例と、学習・評価用の資料を提供する。

## 依存関係

- READMEのLinux x86-64 CPU手順では、Bash、Git、Python 3.10〜3.12、PyTorch、TorchAudio、`.[hf]` extrasを使う。モデル重みの取得にHugging Face CLIを使い、記載例では約1.73 GiBの重みをダウンロードする。

## 実行条件

- READMEに記載されたローカルCPU手順の対象はLinux x86-64。Apple siliconについては、リポジトリをcloneせずCLIを実行する外部手順への案内がある。Tinyの公開SpaceはCPUで動作するとREADMEに記載。GPU推論とFine-tuningの案内もあるが、このREADME抜粋だけでは必要なGPU仕様は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Linux x86-64では、READMEの例に従いリポジトリをcloneし、Python 3.10〜3.12の仮想環境を作成。CPU版PyTorchとTorchAudio、`.[hf]`をインストールし、指定revisionのTiny重みを取得して、`qwen-audio-jev --gpus 0 --checkpoint checkpoints/jev-tiny --input examples/choice.json`を実行する。出力JSONの`answers.instrument_family.choice`を確認する。READMEは同梱の4秒音声例でbassを選び確率0.9983と報告している。これはREADME記載の実行報告であり、独立検証済みの結果ではない。

## 変更履歴

- 2026-12-25: 初回登録
