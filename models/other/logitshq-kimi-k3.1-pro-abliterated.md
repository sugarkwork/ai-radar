---
name: "Kimi K3.1 Pro Abliterated"
genre: "other"
url: "https://huggingface.co/logitshq/Kimi-K3.1-Pro-Abliterated"
model: "logitshq/Kimi-K3.1-Pro-Abliterated"
license: "other"
downloads: 194
likes: 6
created: "2026-11-26"
updated: "2026-12-22"
flags: ["unverified"]
risk_notes: "モデルカードの評価値は作者による報告で、独立検証ではない。重みは約1.56 TBと記載されており、自己ホストの資源条件は大きい。モデルカードは通常例として8×B300/GB300 TP8を挙げる。拒否動作を弱めたモデルであり、配備者にアプリケーション側の安全策と法令・利用条件への対応を求めている。"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/RajanthaR/status/2139251623230615573"]
fetched_at: "2027-01-02T09:08:49Z"
---

# Kimi K3.1 Pro Abliterated

## 出来ること

- Moonshot AIのKimi K3.1 Proをベースに、作者が残差ストリームの拒否方向を除去した派生モデル。モデルカードには推論、ツール呼び出し、画像・動画入力への対応が記載されている。JailbreakBenchなどの拒否率や複数ベンチマークの比較結果も掲載されているが、作者による報告である。

## 目的・背景

- 作者は、拒否動作を弱めた重みを公開し、許可されたセキュリティ研究、AIレッドチーム、信頼・安全性評価、誤拒否の低減などでの利用を想定すると説明している。配備者にはアプリケーション側の安全策と法令・利用条件への対応を求めている。

## 収録ファイル

- Safetensors形式。モデルカードは96 shard、約1.56 TB、MXFP4のルーティング専門家を含む公式チェックポイント形式と記載。Hugging Faceのファイル一覧にはREADME、LICENSE、設定・プロセッサ用コード、重みファイルが掲載されている。ページの8-bitタグだけでは、重み全体の形式を示すとは判断できない。

## 実行条件

- モデルカードはvLLMまたはSGLangでの自己ホスト例を掲載。Transformersの例ではtransformersとaccelerateを使い、trust_remote_code=Trueを指定している。作者は元のmoonshotai/Kimi-K3.1-Proを提供できるSGLang/vLLM環境で置き換え可能と説明し、通常例として8×B300/GB300 TP8を挙げる。実際の要件は環境に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの例では、vLLMは `vllm serve "logitshq/Kimi-K3.1-Pro-Abliterated"`、SGLangは `python3 -m sglang.launch_server --model-path "logitshq/Kimi-K3.1-Pro-Abliterated"` で起動する。Hosted APIを使う場合はLogitsまたはAbliteratorが案内されている。各APIのキーと利用条件を確認する。

## 変更履歴

- 2027-01-02: 初回登録
