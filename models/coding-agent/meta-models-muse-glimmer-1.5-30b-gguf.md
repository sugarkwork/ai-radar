---
name: "Muse Glimmer 1.5 30B GGUF"
genre: "coding-agent"
url: "https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF"
model: "meta-models/Muse-Glimmer-1.5-30B-GGUF"
license: "apache-2.0"
downloads: 1193847
likes: 349
created: "2026-12-10"
updated: "2026-12-18"
flags: []
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/mingzi206/status/2134170257791361053"]
fetched_at: "2026-12-22T12:12:45Z"
---

# Muse Glimmer 1.5 30B GGUF

## 出来ること

- Metaのモデルカードでは、Muse Glimmer 1.5をエージェント作業やコーディング向けのモデルと説明している。テキスト・画像・動画を入力し、テキストを出力する。複数段階の計画やツール呼び出し、画像・文書等の理解も用途として挙げられている。これらは配布元の説明であり、この候補を独立に評価した結果ではない。

## 目的・背景

- Meta Superintelligence Labs作成のMuse Glimmer 1.5（約29.6Bパラメータ）のGGUF版。指定リポジトリにはllama.cpp用INT4のQ4_K、画像・動画用projector（mmproj）、INT4 DFlash-2 drafterが収録されると記載。

## 収録ファイル

- 配布元の説明では、llama.cpp用のINT4モデル（Q4_K）、mmproj、INT4 DFlash-2 drafterを含む。

## 実行条件

- 配布元はllama.cppを使う手順としてmacOS/Linux向けインストールコマンドを示し、モデルを指定してローカルサーバーまたはCLIを起動する例を掲載している。必要なメモリ量や対応ハードウェアの具体的な最低条件は、このGGUFページ上の記載からは確定できない。

対応言語: 自然言語の対応範囲は確認できない。入力モダリティはテキスト・画像・動画、出力はテキストと記載されているが、言語別の対応表は見当たらない。（出典: https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布元記載の例（macOS/Linux）:
```sh
curl -LsSf https://llama.app/install.sh | sh
llama serve -hf meta-models/Muse-Glimmer-1.5-30B-GGUF
# 端末から直接推論する場合
llama cli -hf meta-models/Muse-Glimmer-1.5-30B-GGUF
```
配布元はllama.cpp向けの手順として案内している。実行・再現性は独立確認していない。

## 変更履歴

- 2026-12-22: 初回登録
