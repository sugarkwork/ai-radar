---
name: "ARC-1.0"
genre: "model-serving"
url: "https://huggingface.co/rayline-ai/ARC-1.0"
model: "rayline-ai/ARC-1.0"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "評価値はモデルカードおよびリンク先の技術レポートに記載された配布者側の評価で、独立した再現確認はしていない。実際の品質・費用は入力、利用モデル、価格、実行環境などに依存する。"
downloads: 1476
likes: 48
created: "2026-11-10"
updated: "2026-11-17"
type: "model"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/ai_hakase_/status/2121801633709338998"]
fetched_at: "2026-12-17T04:36:25.933131+00:00"
---

# ARC-1.0

## 出来ること

- 公式モデルカードでは、ARCをAIエージェントの会話からモデル選択や推論設定の判断に使う信号を出す意思決定モデルとして説明している。成功確率やトークン使用量の予測、PII検出、リクエスト分類、質問に対する選択肢別確率の出力などを記載。アプリ側が利用可能なモデル、価格、ポリシーと組み合わせて処理を決める設計。

## 目的・背景

- 公式説明によると、予測とポリシーを分け、モデルの成功見込みやトークン使用量などをもとに、品質・費用・ローカル実行の優先度に応じたルーティングを可能にする。Sage、Swift、prefer-localの設定例が示されている。効果は要求内容、候補モデル、価格設定、実行構成に左右される。

## 収録ファイル

- モデルカードのファイル一覧には、重み、設定・トークナイザー関連ファイル、GGUF形式のファイル、runtime/、question_head/、評価用goldensファイル、README.md、LICENSE、NOTICEなどが掲載されている。

## 実行条件

- 公式モデルカードにはllama.cpp、Ollama、Docker Model Runnerなどを使う手順が掲載されている。llama.cppではmacOS/Linux向けインストール例、Windows向けWinGet例、ソースビルド例がある。必要なメモリ、最低ハードウェア要件、全環境での互換性は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードのllama.cpp手順例：macOS/Linuxでは `curl -LsSf https://llama.app/install.sh | sh` を実行し、`llama serve -hf rayline-ai/ARC-1.0:BF16` でサーバーを起動するか、`llama cli -hf rayline-ai/ARC-1.0:BF16` で端末から推論する。Windowsでは `winget install llama.cpp` の後、同じ `llama serve` または `llama cli` コマンドを使う例が掲載されている。

## 変更履歴

- 2026-12-17: 初回登録
