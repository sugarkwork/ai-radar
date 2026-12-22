---
name: "Maxwell-V1-Flash"
genre: "model-serving"
url: "https://huggingface.co/maxwell-model/Maxwell-V1-Flash"
model: "maxwell-model/Maxwell-V1-Flash"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "unverified。評価値は開発元の報告。投稿の全面的な優位性は確認できず、公式表でも劣る指標がある。6.7倍は256K・同形状のカーネル比較であり、推論全体の高速化ではない。DGX Spark単体での動作条件は確認できない。"
downloads: 2642
likes: 289
created: "2026-10-13"
updated: "2026-11-24"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/NFT_Chen/status/2122566874206752949"]
fetched_at: "2026-12-22T14:29:00Z"
---

# Maxwell-V1-Flash

## 出来ること

- テキスト生成、推論、コード生成、ツール呼び出し、長文処理を想定したMoEモデル。公式カードは最大256Kトークンを記載。開発元の評価ではTerminal-Bench 58.65、SWE-Bench Verified 65.40、BrowseComp 76.30。比較対象や評価設定はモデルカード参照。

## 目的・背景

- 開発元によると総35B・トークン当たり3Bのパラメータ構成（埋め込みを除く）。256個のルーティング対象エキスパートから12個を選択し、4本の残差ストリームとブロック疎注意を利用する。約26Tの多言語トークンによる事前学習を報告している。

## 収録ファイル

- Hugging Faceに分割されたsafetensors重み、設定、トークナイザー関連ファイルを公開。公式GitHubには技術報告PDF、README、examples、LICENSEがある。

## 実行条件

- 公式配備例はDocker、NVIDIA GPU、vLLM用コンテナを使用。NVIDIAドライバー580以上（CUDA 13.0）を要求し、旧ドライバー向けに互換設定を案内。必要メモリはコンテキスト長や実装によって変わる。Apache 2.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式カードではHugging Face CLIの `hf download maxwell-model/Maxwell-V1-Flash --local-dir "$MODEL_DIR"` で取得し、指定の `maxwellmodel/vllm-openai:v0.30.0` コンテナで `vllm serve` を起動する。`--trust-remote-code`、`--block-size 128`、ツール呼び出し用パーサーを指定する。実行前にリモートコードとコンテナの内容を確認する。起動後はOpenAI互換のチャットAPIを利用する。

## 変更履歴

- 2026-12-22: 初回登録
