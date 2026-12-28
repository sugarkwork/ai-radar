---
name: "Muse Glimmer 1.5 30B Hermes Agent-LoRA v5"
genre: "coding-agent"
url: "https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Hermes-Agent-LoRA"
model: "AtomicChat/Muse-Glimmer-1.5-30B-Hermes-Agent-LoRA"
license: "apache-2.0"
downloads: 60530
likes: 33
created: "2026-12-24"
updated: "2026-12-26"
flags: ["unverified"]
risk_notes: "Hugging Faceページに「adapter_config.json: peft.task_type must be a string」というConfiguration Parsing Warningと、PEFTの利用例に「Task type is invalid.」が表示される。PEFT利用への具体的な影響はページ上で説明されていない。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/OLDPANN/status/2137421782319837346"]
fetched_at: "2026-12-28T15:47:04Z"
---

# Muse Glimmer 1.5 30B Hermes Agent-LoRA v5

## 出来ること

- Hermes Agentでのコード修正、失敗したテストからの修正再開、修正確認後の終了を意図したLoRAとGGUFを配布。ページにはAtomic ChatのLocal API Server経由でHermes Agentへ接続する手順と、llama.cppでの実行例がある。

## 目的・背景

- 配布者は、エージェントが回り道を減らし、修正後にテストを通して終了することを目標としていると説明。12件のSWE-bench Verified課題（6つのPythonプロジェクト）を各2シード、各構成24試行、H100 1基で比較したと報告している。これは再利用された小規模サブセットでの配布者報告。ベースラインはゲートウェイキャンセルなし、v5はキャンセルありのため、モデルとキャンセル方針の複合比較。v5はタイムアウト11/24から4/24、サーバー出力token 54,909から44,207となった一方、テスト通過パッチは16/24から15/24、解決した異なる課題は9/12から8/12。配布者自身も品質目標3項目のうち2項目を満たさなかったと記載している。独立した再測定ではない。

## 収録ファイル

- ページ記載の選択肢は、v5をscale 0.625で含む27.85Bパラメータの単体GGUF（9.21 GB）、Standard base（7.95 GB）と組み合わせるGGUF LoRA（58.8 MB）、およびMuse Glimmer 1.5 30B BF16向けPEFTアダプター。

## 実行条件

- ページの例ではAtomic ChatのLocal API ServerとHermes AgentをOpenAI互換のカスタムプロバイダーで接続し、表示されたモデルIDとローカルAPI URLを設定する。別の実行例はMuse Glimmer対応のllama.cpp。GGUF単体を読み込むだけではリクエストキャンセルは有効にならず、トークン削減比較で使ったゲートウェイキャンセル方針が別途必要。本文にはコンテキスト長16,384のローカル例もある。必要VRAMなど機器要件の明記は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Atomic ChatではModelsから対象リポジトリの9.21 GBのIQ2_XXS_S.ggufを選び、Integrations → Local API Serverでモデルを起動。APIの/modelsでモデルIDを確認し、Hermes Agentのcustom OpenAI-compatible providerに表示されたURLとIDを設定する。ファイル・ターミナルツールを有効にする場合は使い捨てチェックアウトを使うようページが案内している。GGUFを使う場合、別のLoRAを重ねて読み込まない。

## 変更履歴

- 2026-12-28: 初回登録
