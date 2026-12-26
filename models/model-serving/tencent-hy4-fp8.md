---
name: "Tencent Hy4-FP8"
genre: "model-serving"
url: "https://huggingface.co/tencent/Hy4-FP8"
model: "tencent/Hy4-FP8"
license: "other"
downloads: 3126
likes: 23
created: "2026-11-18"
updated: "2026-11-26"
flags: ["unverified"]
risk_notes: "Tencent Hy Licenseの利用条件はライセンス本文を確認して判断すること。自然言語の対応範囲と日本語対応はモデルカードに明記なし。公開者の性能・効果に関する説明は独立評価ではない。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/aiaicreate/status/2123781154449035646"]
fetched_at: "2026-12-26T02:22:26.026786+00:00"
---

# Tencent Hy4-FP8

## 出来ること

- Tencentのモデルカードによると、テキストと画像を入力して応答するマルチモーダル指示追従モデル。画像理解、コーディング、研究・業務支援などの用途例が挙げられている。用途やベンチマーク上の性能説明は公開者による記載。

## 目的・背景

- Hy4のFP8量子化版。モデルカードには、MoE構成、疎注意機構、IndexCache、推測デコード用DFly2を採用すると記載されている。

## 収録ファイル

- Hugging FaceのモデルリポジトリにSafetensors形式の重みを掲載。カードの表記ではモデル全体は774B parameters、テンソル型はBF16・F8_E4M3・F32。

## 実行条件

- モデルカードはvLLMまたはSGLangでの配備を案内し、例ではGPU利用とテンソル並列数8を指定している。実際に必要なGPU構成・メモリ量は環境や設定によるため、掲載例だけから最低条件は確定できない。Inference Providerには未配備と表示。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式カードの例ではvLLMまたはSGLangでモデルをサーブし、OpenAI互換APIのchat completionsへリクエストする。vLLMの例では画像入力上限を1、動画を0に指定し、SGLang例ではtensor parallelを8に設定する。詳細はモデルカードのQuickstartとDeploymentを参照。

## 変更履歴

- 2026-12-26: 初回登録
