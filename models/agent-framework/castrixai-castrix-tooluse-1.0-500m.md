---
name: "castrix-tooluse-1.0-500m"
genre: "agent-framework"
url: "https://huggingface.co/CastrixAI/castrix-tooluse-1.0-500m"
model: "CastrixAI/castrix-tooluse-1.0-500m"
license: "apache-2.0"
downloads: 142
likes: 1
created: "2026-12-08"
updated: "2026-12-08"
flags: ["unverified"]
risk_notes: "単一ターン73.3%、複数ターン69.9%などの評価値は作者の報告で、独立再現や評価条件の詳細はこの確認では確かめられていない。モデルカードは研究・デモ用とし、事実知識や回答の信頼性に限界がある旨を記載している。"
type: "model"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/rS_alonewolf/status/2130394986567160140"]
fetched_at: "2026-12-29T00:49:58Z"
---

# castrix-tooluse-1.0-500m

## 出来ること

- Web検索、計算機、Python、文書検索のどれを呼び出すか、または直接回答するかを出力するツール利用向け言語モデル。モデルカードの例では、ツール定義をチャットテンプレートに渡して生成し、ツール結果を会話へ追加して再生成する。実際のツール実行は利用側で実装する。

## 目的・背景

- Castrixがゼロから学習した467Mパラメータの研究・デモモデル。モデルカードによると、単一のノートPC向けGPUで学習した。小型モデルのツール利用実験を目的としており、作者はモデル単体の知識や回答信頼性に限界があると説明している。

## 収録ファイル

- Hugging Faceモデルリポジトリでモデル重みとトークナイザーを配布。モデルカードではApache-2.0の重みと記載。ファイル一覧の個別内容は今回確認できていない。

## 実行条件

- モデルカードの利用例はPythonのTransformers（バージョン5.17でテストと記載）を使い、AutoTokenizer、AutoModelForCausalLM、PyTorchテンソルで生成する。必要なGPUメモリやCPUでの実行可否は確認できていない。

対応言語: 英語。モデルカードは返信の綴りをBritish spellingと説明している。（出典: https://huggingface.co/CastrixAI/castrix-tooluse-1.0-500m）
日本語対応: 日本語対応の記載は確認できず、モデルカード上の対応言語は英語。日本語のツール指示・回答が可能かは不明。（出典: https://huggingface.co/CastrixAI/castrix-tooluse-1.0-500m）

## 使い方

- モデルカードの例に沿ってリポジトリIDからトークナイザーとモデルをロードし、messagesとtoolsをapply_chat_templateへ渡して生成する。出力の<|call|>に続くJSONツール呼び出しを利用側で実行し、その結果をtoolメッセージとして会話へ追加してから再生成する。モデルカードの例では<|answer|>が直接回答の開始を示す。

## 変更履歴

- 2026-12-29: 初回登録
