---
name: "FramePack"
genre: "video-gen"
url: "https://github.com/lllyasviel/FramePack"
repo: "lllyasviel/FramePack"
license: "Apache-2.0"
stars: 17470
language: "Python"
created: "2025-04-12"
updated: "2025-10-16"
forks: 1771
open_issues: 503
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 76
archived: false
flags: ["unverified"]
risk_notes: "投稿の「すべて無料」という料金条件はREADMEから確認できません。Windows版はモデルをHuggingFaceから自動取得し、30GB超のダウンロードが必要とREADMEに記載されています。性能値は作者の説明であり、独立実測ではありません。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/heybhumi_/status/2133034354582659127"]
fetched_at: "2026-12-17T05:19:08.506071+00:00"
---

# FramePack

## 出来ること

- 次フレーム（区間）予測で動画を段階的に生成するデスクトップソフトです。GUIでは画像をアップロードしてプロンプトを入力し、生成動画とプレビューを確認できます。READMEは入力コンテキストを一定長に圧縮し、動画の長さにかかわらず生成負荷が一定になると説明しています。

## 目的・背景

- 動画拡散を画像拡散のように扱えるようにすることを目指す、論文に基づく公式実装です。

## 依存関係

- Linuxでは独立したPython 3.10環境を推奨し、PyTorch、torchvision、torchaudioとrequirements.txtのインストール手順を掲載しています。Windows向けワンクリックパッケージにはCUDA 12.6とPyTorch 2.6が含まれます。モデルはHuggingFaceから自動ダウンロードされ、30GB超が必要と記載されています。

## 実行条件

- README記載の要件は、fp16とbf16に対応するNVIDIA RTX 30XX/40XX/50XX GPU、LinuxまたはWindows、GPUメモリ6GB以上です。GTX 10XX/20XXは未テストとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsではREADME記載のワンクリックパッケージを展開し、update.batを実行してからrun.batを実行します。Linuxでは独立したPython 3.10環境を用意し、README記載のPyTorch CUDA 12.6版とrequirements.txtをインストールして、python demo_gradio.pyを実行します。

## 変更履歴

- 2026-12-17: 初回登録
