---
name: "ComfyUI-MAGI2-Mamad"
genre: "video-gen"
url: "https://github.com/mamad8c/ComfyUI-MAGI2-Mamad"
repo: "mamad8c/ComfyUI-MAGI2-Mamad"
license: "unknown"
stars: 7
language: "Python"
created: "2026-12-29"
updated: "2026-12-30"
forks: 0
open_issues: 0
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 15
size_kb: 40090
archived: false
flags: ["unverified"]
risk_notes: "READMEには「Non-commercial use only」とある。Windowsでの動作は未確認。リポジトリのライセンス情報は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/rS_alonewolf/status/2138130463113806269"]
fetched_at: "2026-12-30T06:31:12.731022+00:00"
---

# ComfyUI-MAGI2-Mamad

## 出来ること

- MAGI-2を使った音声付き動画生成をComfyUI上で実行するノード。テキストからの生成、複数クリップの同時生成、入力音声や画像の利用などの手順がREADMEからリンクされている。

## 目的・背景

- READMEは、482 billion weightsのモデルを限られたGPUメモリで動かすため、専門家ごとに1・2・4 bitを割り当て、SSDからの読み込み量を抑える方式を説明している。複数生成ではSSDから読み込んだデータを共有するとしている。

## 依存関係

- NVIDIA GPU、ComfyUI 0.50以降、CUDA 12.8以降向けのPyTorch、NVIDIA driver 580以降が必要。READMEは32 GB RAMと空き340 GBのNVMe SSDを案内し、24 GB RAMでも動作した例を記載している。

## 実行条件

- READMEによるとRTX 30・40・50世代のGPUを対象とし、20〜48 GBでテストした。Linuxでテスト済み。Windowsは動作確認を促しており、確認済みとはしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIのPython環境を有効にして、README記載のgit cloneコマンドでノードをcustom_nodes/ComfyUI-MAGI2-Mamadへ配置する。続いてREADMEの案内どおり必要な重み・VAEを取得し、ComfyUIを再起動する。TemplatesからComfyUI-MAGI2-Mamadのmagi2_home_t2vを選び、Runを実行する。

## 変更履歴

- 2026-12-30: 初回登録
