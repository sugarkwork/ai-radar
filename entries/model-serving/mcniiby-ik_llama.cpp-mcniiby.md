---
name: "ik_llama.cpp-mcniiby"
genre: "model-serving"
url: "https://github.com/Mcniiby/ik_llama.cpp-mcniiby"
repo: "Mcniiby/ik_llama.cpp-mcniiby"
license: "MIT"
stars: 3
language: "C++"
created: "2026-10-28"
updated: "2026-11-23"
forks: 0
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 101290
archived: false
flags: ["unverified"]
risk_notes: "作者は未保守の実験スナップショットと明記しています。速度・品質の数値はREADME記載の作者測定で、独立検証ではありません。実機測定はRTX 5070 Ti 1台のみで、RTX 30/40向けビルドは実機未検証です。日本語を含む任意言語の入力に対応するとREADMEにありますが、非ラテン文字の出力ヘッドは一部トークンを落とし、短いトークンに分割される場合があります。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2125546107409137937"]
fetched_at: "2026-12-28T21:27:08.541402+00:00"
---

# ik_llama.cpp-mcniiby

## 出来ること

- IQ3_QTの量子化形式とCPU/CUDAカーネル、Inkling 2 Miniのモデル対応、MoEやattention等のCUDAデコード処理を含むフォークです。READMEにはInkling 2 Mini用GGUFの利用、llama-serverの起動例、ベンチマーク結果が記載されています。速度・品質の数値はREADMEに示された作者測定です。

## 目的・背景

- READMEでは、16 GBの一般向けGPU 1枚で新しいMoEモデルを高速に動かすことを目的とする研究フォークと説明しています。未保守の実験スナップショットで、サポートや更新の約束はないと明記されています。

## 依存関係

- READMEのビルド例はCMake、Ninja、CUDAを使い、CUDA 12.8以降を指定しています。CUDA対応ビルドのほか、llama-serverとllama-benchをビルドする手順が示されています。

## 実行条件

- README記載のQuick startはLinuxとCUDA 12.8以降を対象としています。RTX 30/40向けビルドはsm_90専用経路を除外し、実機では未テストと記載されています。長文脈のdecode attention kernelはq8_0 KVのみ対応との記載があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、リポジトリをcloneし、CMakeでCUDAビルドを設定してllama-serverとllama-benchをビルドします。その後、Inkling 2 Mini用GGUFを指定してREADME記載の引数でllama-serverを起動します。CUDAアーキテクチャ番号や開発用量子化型の指定例もREADMEにあります。

## 変更履歴

- 2026-12-28: 初回登録
