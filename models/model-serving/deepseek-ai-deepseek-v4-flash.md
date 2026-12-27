---
name: "DeepSeek-V4-Flash"
genre: "model-serving"
url: "https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash"
model: "deepseek-ai/DeepSeek-V4-Flash"
license: "mit"
flags: ["unverified"]
risk_notes: "投稿者の報告ではDeepSeek V4 Flashは動作しなかった。公式資料はモデルを284Bパラメータ、混合FP4/FP8、コンテキスト長1Mと説明しているが、当該GPU構成での実行可否や必要メモリ量は未確認。"
downloads: 493763
likes: 2381
created: "2026-04-22"
updated: "2026-06-22"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2132085758005809258"]
fetched_at: "2026-12-27T01:04:44.064132+00:00"
---

# DeepSeek-V4-Flash

## 出来ること

- テキスト生成用のMixture-of-Experts言語モデル。公式モデルカードでは総パラメータ数284B、活性化パラメータ13B、コンテキスト長1M、MoE専門家パラメータFP4・その他の多くをFP8とする混合精度と説明されている。Transformers、vLLM、SGLangからの利用例が掲載されている。

## 目的・背景

- DeepSeek-V4シリーズのプレビュー版として公開されたモデル。長文コンテキストでの効率化などの設計意図や評価結果は作者の説明であり、掲載されたベンチマークを独立した実測結果とは扱わない。

## 収録ファイル

- Hugging Face上の deepseek-ai/DeepSeek-V4-Flash リポジトリでモデルファイルを配布。モデルカードはMITライセンスと記載。

## 実行条件

- 公式カードにはTransformersでのロード例（transformers、accelerate）、vLLMおよびSGLangのサーバー起動例がある。Think Maxではコンテキストウィンドウ384K以上を推奨。必要GPUメモリや投稿者環境での実行可否は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式カードの例ではTransformersのpipelineにモデルIDを指定するか、vLLMで `vllm serve "deepseek-ai/DeepSeek-V4-Flash"` を実行してサーバーを起動する。カードにはOpenAI互換形式のcurl呼び出し例も掲載。チャットテンプレートはJinja形式で同梱されず、メッセージの符号化・出力解析には専用encodingフォルダを使うと説明されている。

## 変更履歴

- 2026-12-27: 初回登録
