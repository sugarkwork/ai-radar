---
name: "VelvetVoice"
genre: "tts-audio"
url: "https://github.com/ysharma3501/VelvetVoice"
repo: "ysharma3501/VelvetVoice"
license: "Apache-2.0"
stars: 30
language: "Python"
created: "2026-11-28"
updated: "2026-11-30"
forks: 1
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 73
archived: false
flags: ["unverified"]
risk_notes: "README記載の生成速度とメモリ使用量は配布者の主張で、独立した実測値ではない。対応言語はREADMEで確認できない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Yatharth3501/status/2127516063969452245"]
fetched_at: "2026-12-01T02:34:19.511901+00:00"
---

# VelvetVoice

## 出来ること

- READMEでは、テキストからの音声合成、音声ファイルを使ったvoice cloning、テキスト指示による声の生成（感情・ピッチ・話速・音色の指定）、複雑な記号や表記を扱うテキスト正規化を紹介している。プリセット音声、バッチ生成、ストリーミング生成の案内もある。配布者はGPUでリアルタイムの60～600倍、CPUで2～20倍の速度と、約250 MB～2.5 GB未満のメモリ使用量を主張しているが、独立した測定ではない。

## 目的・背景

- 軽量で高速な、1-step flow-matching方式のText-to-Speechモデルとして紹介されている。

## 依存関係

- GitHubからpipでインストールする手順がある。GPUでtext-normalizerを使う場合は、CUDAのバージョンに応じたllama-cpp-pythonのwheelを追加インストールする案内がある。その他の依存関係はREADMEから確認できない。

## 実行条件

- 使用例ではbundleにsmallまたはmini、deviceにcpuまたはcudaを指定する。初回にモデル重みをダウンロードした後は、ローカルでオフライン実行できるとREADMEに記載されている。音声複製には最低3秒の音声ファイルを使うよう案内がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、`pip install git+https://github.com/ysharma3501/VelvetVoice.git`で導入し、`from velvet_tts import VelvetVoice`から`VelvetVoice(bundle="small", device="cpu")`を初期化して、`velvet.gen("Hey, this is VelvetVoice!", voice="anna", output_path="output.wav")`のように生成する。

## 変更履歴

- 2026-12-04: 初回登録
