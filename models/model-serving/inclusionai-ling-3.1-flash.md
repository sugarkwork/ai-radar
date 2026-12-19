---
name: "Ling-3.1-flash"
genre: "model-serving"
url: "https://huggingface.co/inclusionAI/Ling-3.1-flash"
model: "inclusionAI/Ling-3.1-flash"
license: "mit"
downloads: 6344
likes: 195
created: "2026-10-13"
updated: "2026-11-23"
flags: ["unverified"]
risk_notes: "投稿は量子化版を案内しているが、各配布物のファイル内容やこの公式モデルとの対応関係は未確認。投稿者の「本地可跑」という表現は一般的なPCでの実行を保証しない。"
type: "model"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/NFT_Chen/status/2122078789715014060"]
fetched_at: "2026-12-19T21:15:13Z"
---

# Ling-3.1-flash

## 出来ること

- 公式モデルカードは、560B総パラメータ、トークンあたり25B活性化パラメータ、1Mトークンのコンテキストを持つHybrid-linear MoEの推論モデルと説明している。一般エージェント、検索、オフィス業務、ソフトウェア開発などで改善したという記述は提供者の報告であり、独立評価としては扱わない。

## 目的・背景

- 投稿者はLing系列を含む複数モデルのローカル利用を紹介し、Hugging Face CLIで量子化ファイルを取得する例を提示している。投稿内の「最强」「本地可跑」などは投稿者の表現。公式READMEにはSGLangおよびvLLMの推論手順がある。

## 収録ファイル

- 公式リポジトリはSafetensors形式。投稿者は別途、Ling-3.1-Flash量子化版の配布先を案内しているが、その配布物の内容や公式モデルとの対応は確認していない。

## 実行条件

- 公式READMEのSGLang例は8×H200（TP8・EP8）を示し、4×GB300ではTP4・EP4を指定する。vLLM例はソース取得・インストールを含み、tensor parallel size 8とremote codeの信頼設定などを指定する。通常のPCでの実行条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEのSGLang手順は、`docker pull lmsysorg/sglang:dev-ling-3.1-flash`でイメージを取得し、`python3 -m sglang.launch_server --model-path inclusionAI/Ling-3.1-flash --tp 8 --ep 8 --speculative-algorithm NEXTN --host 0.0.0.0 --port 30000`でサーバーを起動する。投稿者は量子化ファイルの取得例として`hf download OWNER/REPO --include "*Q4_K_M*" --local-dir ./MODEL`を示す。手順の記載は確認したが、この環境での動作は未確認。

## 変更履歴

- 2026-12-19: 初回登録
