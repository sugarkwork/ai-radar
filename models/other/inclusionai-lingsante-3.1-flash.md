---
name: "LingSante-3.1-flash"
genre: "other"
url: "https://huggingface.co/inclusionAI/LingSante-3.1-flash"
model: "inclusionAI/LingSante-3.1-flash"
license: "mit"
flags: ["unverified"]
risk_notes: "ベンチマーク値や他モデルとの比較は配布者が報告したもので、独立実測として確認していない。モデルカードは研究・評価用途に限定し、医療機器ではなく、診断・処方・治療の独立した根拠にしないよう明記。長文脈対応も関連情報の完全な取得を保証しない。"
downloads: 4912
likes: 236
created: "2026-11-19"
updated: "2026-12-11"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/NFT_Chen/status/2124525702943027347"]
fetched_at: "2026-12-27T03:27:01Z"
---

# LingSante-3.1-flash

## 出来ること

- 公式モデルカードでは、複雑な医療推論、医療文献の分析・エビデンス統合、医療文書の分析、構造化情報抽出、検索拡張医療アプリケーション、ツール利用エージェントの研究・評価を用途として挙げている。モデルカード記載の性能・能力は配布者の説明であり、臨床上の有効性を示すものではない。

## 目的・背景

- 医療情報の不完全さ、患者ごとの違い、運用・コンプライアンス要件に対応する目的で、医療推論と複数段階のワークフロー実行を統合したと説明されている。公式モデルカードは研究・評価用途とし、独立した診断、処方、治療判断への使用を禁止している。

## 収録ファイル

- Hugging Faceのモデルリポジトリで重みファイルを配布。カード上のモデルサイズ表示は572B params、テンソル型はBF16、F32、F8_E4M3。

## 実行条件

- 公式QuickstartはSGLangまたはvLLMを使用。SGLang例は8×H200（TP8+EP8）、または4×GB300を示す。vLLM例はtensor parallel size 8とリモートコード許可を指定。モデルカードに記載された例のGPU構成・設定が実利用環境で動作することは独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードのSGLang例では、指定Dockerイメージを取得し、`python3 -m sglang.launch_server --model-path inclusionAI/LingSante-3.1-flash --tp 8 --ep 8`等でサーバーを起動、OpenAI互換の`/v1/chat/completions`へリクエストする。vLLMの環境準備・起動例も掲載。コマンド全文と構成条件はモデルカードを参照。

## 変更履歴

- 2026-12-27: 初回登録
