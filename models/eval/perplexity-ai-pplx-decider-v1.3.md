---
name: "Perplexity Decider v1.3 (pplx-decider-v1.3)"
genre: "eval"
url: "https://huggingface.co/perplexity-ai/pplx-decider-v1.3"
model: "perplexity-ai/pplx-decider-v1.3"
license: "apache-2.0"
downloads: 5587
likes: 92
created: "2026-11-09"
updated: "2026-11-25"
flags: ["unverified"]
risk_notes: "Perplexityによる性能評価・改善の説明は同社の報告であり、利用者のタスクでの性能を保証しません。利用者向け自然言語の対応範囲と日本語対応は、確認した一次資料では明記されていません。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ai_hakase_/status/2121589914328334822"]
fetched_at: "2026-12-15T10:40:12Z"
---

# Perplexity Decider v1.3 (pplx-decider-v1.3)

## 出来ること

- 公式モデルカードは、choice（選択肢分類）、noul（二択判定）、score（段階評価）、locate（stateからのテキストスパン抽出）を説明しています。locateは該当テキスト、文字位置、confidence scoreを返す機能として記載されています。モデルカードが説明する機能であり、個別タスクでの性能を保証するものではありません。

## 目的・背景

- PerplexityはDeciderを分類などの判断タスク向けモデルとして説明し、v1.3でLocateを追加したとしています。性能や改善に関する評価は公開者による報告です。

## 収録ファイル

- 対象リポジトリにはREADME.md、LICENSE、NOTICE、Pythonソース、設定・トークナイザー関連ファイル、BF16 safetensors重み、readout.safetensorsなどが掲載されています。READMEのfront matterはQwen/Qwen3.8-27Bを基盤とするfine-tune、PyTorchライブラリと記載しています。

## 実行条件

- README記載の条件はPython 3.12以上、BF16重み約49 GiBに加えて作業用メモリを確保できるCUDA GPUです。requirements.txtの依存はtorch、transformers、safetensors、pillow、torchvision、huggingface-hubです。READMEはHugging Face tokenでの認証を案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEの例ではhuggingface_hub.snapshot_download("perplexity-ai/pplx-decider-v1.3")でチェックポイントを取得し、チェックポイント内のsource/srcをPythonパスに追加してpplx_decider.Deciderを読み込みます。Decider.from_pretrained(checkpoint, device="cuda")で初期化し、decide()にstateとquestionsを渡します。質問形式はchoice、noul、score、locateです。choiceは選択肢とcriteria、scoreはcriteriaを指定します。出力のanswersから結果を取得し、locateではspansのstart、end、text、scoreを参照する例が示されています。記載は公式READMEの手順です。

## 変更履歴

- 2026-12-15: 初回登録
