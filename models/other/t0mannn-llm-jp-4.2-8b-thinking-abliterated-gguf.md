---
name: "llm-jp-4.2-8b-thinking-abliterated-GGUF"
genre: "other"
url: "https://huggingface.co/T0MANnn/llm-jp-4.2-8b-thinking-abliterated-GGUF"
flags: ["unverified"]
risk_notes: "引用投稿の「8Bで33B越え」を裏付ける比較対象や評価条件は、対象モデルカードでは確認できなかった。配布者の評価結果は独立検証されていない。"
model: "T0MANnn/llm-jp-4.2-8b-thinking-abliterated-GGUF"
downloads: 0
likes: 3
created: "2026-12-28"
updated: "2026-12-28"
license: "apache-2.0"
type: "model"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/rS_alonewolf/status/2137710357007527995"]
fetched_at: "2026-12-29T11:19:27Z"
---

# llm-jp-4.2-8b-thinking-abliterated-GGUF

## 出来ること

- llm-jp-4.2-8b-thinkingを基に、回答拒否の挙動を抑える改変を施したテキスト生成モデルのGGUF版。配布者はQ4_K_M版の単一ターン評価400問で明示的な拒否が0件、最終回答あり388件、トークン上限到達12件だったと報告している。回答内容の正確性は監査しておらず、複数ターンや別のサンプリング設定での結果は異なり得る。

## 目的・背景

- 配布者によると、重み空間での射影とFFNの部分的な編集を用いて拒否挙動を抑制した派生版。LLM-jpによる公式リリースではない。配布者は、有害、不快または不正確な内容を生成し得ると説明している。

## 収録ファイル

- BF16版（16.01 GB）とQ4_K_M版（5.12 GB）のGGUFファイル、およびチェックサムを配布。ライセンスはApache-2.0と明記されている。

## 実行条件

- モデルカードはllama.cpp、llama-cpp-python、LM Studio、OllamaなどのGGUF対応ランタイムを挙げる。必要メモリやGPU容量の最低条件は確認できなかった。

対応言語: 配布者は日英のプロンプトを含む評価を報告している。その他の対応言語は未確認。（出典: https://huggingface.co/T0MANnn/llm-jp-4.2-8b-thinking-abliterated-GGUF）
日本語対応: 日本語の入力を含む配布者評価がある。生成品質は評価条件に依存する。（出典: https://huggingface.co/T0MANnn/llm-jp-4.2-8b-thinking-abliterated-GGUF）

## 使い方

- 配布ページの例では、Q4_K_Mファイルを取得し、llama-serverの-mに指定して起動する。例の設定は「-ngl 99 -fa on --jinja -c 8192 --temp 0.6 --top-p 0.95」。llama-cpp-pythonからモデルパスを指定してチャット補完を呼び出す例も掲載されている。

## 変更履歴

- 2026-12-29: 初回登録
