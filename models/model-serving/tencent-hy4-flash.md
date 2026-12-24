---
name: "Tencent Hy4-flash"
genre: "model-serving"
url: "https://huggingface.co/tencent/Hy4-flash"
model: "tencent/Hy4-flash"
license: "other"
flags: ["unverified"]
risk_notes: "公式モデルカードは1Mトークンのコンテキストを説明しているが、元投稿の量子化GGUFを使う手順例は-c 32768（32K）。64GB Macでの約49GB構成と実行条件はAtomicChat側の報告であり、公式モデルカードによる実機確認ではない。AtomicChatはCUDA機での計測値を示し、Macでは未計測としている。"
downloads: 29200
likes: 626
created: "2026-11-17"
updated: "2026-12-23"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/NFT_Chen/status/2123105260873146452"]
fetched_at: "2026-12-24T06:45:58Z"
---

# Tencent Hy4-flash

## 出来ること

- 公式モデルカードによると、Hy4-flashはテキストと画像を入力として受け取り、テキストを生成するモデル。コンテキスト長は最大1,048,576トークンと記載されている。公式カードにはTransformers、vLLM、SGLangなどを使う例がある。

## 目的・背景

- Tencentは、Hy4-flashを220Bパラメータ（Engramを含む）、トークンごとの活性パラメータ約12Bのモデルとして説明している。構成要素としてMoE、Hybrid Attention、LatentMoE、Engramを挙げている。これらの構成や性能評価はTencentのモデルカードに記載された説明であり、独立評価ではない。

## 収録ファイル

- 公式Hugging FaceリポジトリにはTencentのモデルファイルとモデルカードがある。元投稿が示すGGUF配布物はAtomicChat/Hy4-flash-GGUFの別リポジトリ。AtomicChatの説明では、主モデルGGUF、Engramテーブル用GGUF、画像入力用mmprojを分け、Engramテーブルを別ファイルに置く構成。公式モデルとAtomicChatの量子化配布物を混同しないこと。

## 実行条件

- 公式モデルカードにはTransformers、vLLM、SGLangでの実行例が記載されている。元投稿のllama.cppコマンドは、Hy4-flash対応を加える未マージのPR #32517を使うAtomicChat配布物向け。AtomicChatはテスト対象コミットを0a054d0bとしており、64GB Macでの実行を案内する一方、同構成のMac実測はしていないと明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードでは、Transformersのimage-text-to-textパイプラインや、vLLM・SGLangのサーバー起動例を掲載している。AtomicChat配布物を使う場合は、同配布ページの案内に従ってPR #32517のllama.cppをビルドし、主GGUFを-m、画像入力にはmmprojを--mmprojで指定する。AtomicChat例のコンテキスト指定は-c 32768。元投稿の「MacでGPUメモリ制限を上げる」設定もAtomicChatの手順に記載されている。

## 変更履歴

- 2026-12-24: 初回登録
