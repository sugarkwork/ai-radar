---
name: "Sage-NCP-Preview-9B-Agent"
genre: "agent-framework"
url: "https://huggingface.co/internlm/Sage-NCP-Preview-9B-Agent"
model: "internlm/Sage-NCP-Preview-9B-Agent"
license: "apache-2.0"
downloads: 29
likes: 0
created: "2026-12-23"
updated: "2026-12-24"
flags: []
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2136104470924677438"]
fetched_at: "2026-12-24T21:58:18Z"
---

# Sage-NCP-Preview-9B-Agent

## 出来ること

- 複数段階のタスクでツール呼び出しを要求し、ツール結果を受けて次の処理を決めるテキスト生成モデル。呼び出しの検証と実行は利用側のアプリケーションが行います。

## 目的・背景

- Base-Agenticを起点に、推論と複数段階のツール利用例で教師あり微調整したAgentチェックポイントです。モデルカードは強化学習を使っていないと説明しています。

## 収録ファイル

- モデルカードでは8.9BパラメーターのBF16重みと説明されています。LMDeployの手順はSafetensorsの5シャードとインデックス、設定、トークナイザーを揃えるよう案内しています。

## 実行条件

- Transformersの例はPython 3.12とBF16対応CUDA GPUを指定。LMDeployの例はLinux x86-64、Python 3.12、CUDA 12.8、NVIDIA H200を指定し、約18 GBの重みに加えて環境・ビルドキャッシュ用の容量が必要とされています。APIサーバーの既定セッション長は32,768トークンで、最大262,144トークンはGPUメモリーに依存します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Transformers例ではPyTorch、Transformers、Accelerate、flash-linear-attention、fla-coreの指定バージョンを導入し、モデルとチャットテンプレートを読み込んで生成します。ツール利用では関数スキーマをテンプレートに渡し、呼び出し名と引数を検証してから実行し、結果を会話へ戻して次の生成を行います。カードは`trust_remote_code`を有効にする前に同梱コード等を確認するよう案内しています。

## 変更履歴

- 2026-12-24: 初回登録
