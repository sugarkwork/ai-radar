---
name: "SWE-PreTrain Baseline 22.8M"
genre: "coding-agent"
url: "https://huggingface.co/wchai/swe-pretrain-baseline-22.8m"
model: "wchai/swe-pretrain-baseline-22.8m"
license: "other"
flags: ["unverified"]
risk_notes: "モデルカード記載のSWE-bench Verified pass@1は0/91および0/484。これは作者側の評価報告で、独立実測ではありません。"
downloads: 84
likes: 0
created: "2026-12-07"
updated: "2026-12-07"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2130516291823759392"]
fetched_at: "2026-12-29T00:00:00+09:00"
---

# SWE-PreTrain Baseline 22.8M

## 出来ること

- コーディングエージェントの会話形式テキストを入力して、テキスト生成を行う。モデルカードにはリポジトリ課題を解くエージェント向けのプロンプト例と、Pythonからの生成例がある。

## 目的・背景

- SWE-PreTrainの学習ミックスを1エポック学習したベースラインモデル。モデルカード記載の評価では、495セッションの開発分割でAgenticBPB 0.17298、SWE-bench Verified pass@1はsubset91で0/91、484タスクで0/484。評価の記載は配布者による報告。

## 収録ファイル

- model.pt（float32 PyTorch state_dict）、config.json、tokenizer.json、LICENSE、Llama-3-LICENSE.txt、Llama-3-NOTICE.txt、README.md。

## 実行条件

- モデルカードの推論例は公開swe-pretrainパッケージとPyTorchを使用。CPUまたはGPUで動作すると記載され、対応Linux CUDA GPUではHopper FlashAttention-3/Tritonカーネルを有効化できる。Hugging Face Transformers形式の同一重みを使う場合は別リポジトリで、trust_remote_code=Trueが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布元のQuickstartでは、公式GitHubリポジトリをcloneしてpip install -e ./swe-pretrainを実行後、swe_pretrain.models.load("wchai/swe-pretrain-baseline-22.8m", device="cuda")で読み込み、M.generate(prompt, max_new_tokens=256, temperature=0.0)で生成する例を掲載。CPU利用時はdeviceをCPUにし、fast kernelsを無効化する設定が案内されている。

## 変更履歴

- 2026-12-28: 初回登録
