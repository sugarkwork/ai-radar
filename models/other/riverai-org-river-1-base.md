---
name: "River-1-Base"
genre: "other"
url: "https://huggingface.co/riverai-org/River-1-Base"
model: "riverai-org/River-1-Base"
license: "other"
downloads: 0
likes: 207
created: "2026-12-31"
updated: "2026-12-31"
flags: ["unverified"]
risk_notes: "ベンチマーク、学習効率、GPU使用数、開発期間、費用はRiver AIの自己報告で、独立検証は確認できていません。完全な重みはモデルカード記載で約5.32 TBです。"
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/yupengfei990919/status/2138819934356430966"]
fetched_at: "2027-01-01T02:50:40Z"
---

# River-1-Base

## 出来ること

- 事前学習済みのオープンウェイト基盤モデルです。モデルカードはTransformers、vLLM、SGLangでの利用例を掲載しています。公式説明では、総パラメータ2.66兆、トークンごとの活性パラメータ52.8B、ネイティブコンテキスト長1,048,576トークンとされています。

## 目的・背景

- River AIは、組織がモデルを所有し、自分たちのデータや用途に合わせて改良できるようにする目的を掲げています。同社によると、River-1-Baseは4人のチームが約60日で開発し、2,304基のNVIDIA GB300 GPUで学習しました。これらの開発・学習情報と性能評価はRiver AIの公表内容です。

## 収録ファイル

- モデルカードは、BF16主体のsafetensors 254 shard、合計4,957.64 GiB（約5.32 TB）と記載しています。設定、トークナイザー、モデル実装および数値計算関連ファイルも掲載されています。

## 実行条件

- モデルカードはPyTorch、Transformers、safetensors、Accelerate、NumPyを使う参照実装と、Transformers・vLLM・SGLangでの利用例を掲載しています。Serving NotesではEngramテーブルをCPUメモリに置き、expert/tensor方向へ分散する構成を説明しています。完全な重みの実行に必要な具体的GPU構成や各環境での動作は確認できていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのTransformers例では、AutoTokenizerとAutoModelForCausalLMをtrust_remote_code=Trueで読み込みます。基盤モデルであり、指示調整済みのチャットモデルではありません。カードは文書・コード補完向けのraw promptを案内し、評価プロトコルに応じてBOS token ID 128000を明示する例を掲載しています。vLLMとSGLangの起動・completion API例もあります。

## 変更履歴

- 2027-01-01: 初回登録
