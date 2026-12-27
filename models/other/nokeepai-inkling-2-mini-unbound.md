---
name: "Inkling-2-Mini-Unbound"
genre: "other"
url: "https://huggingface.co/nokeepai/Inkling-2-Mini-Unbound"
model: "nokeepai/Inkling-2-Mini-Unbound"
license: "apache-2.0"
flags: ["malicious", "unverified"]
risk_notes: "モデルカードが有害・危険・違法な依頼への応答を明記し、安全性学習がないと説明している。 モデルカードは、このモデルが有害・危険・違法な依頼にも詳細に応じ、安全性学習を戻していないと明記している。独自の安全対策なしにエンドユーザー向けに展開しないよう注意を促している。反復率や有用回答率などの評価値は配布者の報告であり、独立実測ではない。"
downloads: 5939
likes: 257
created: "2026-11-21"
updated: "2026-12-26"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2124790690844430462"]
fetched_at: "2026-12-27T10:55:57Z"
---

# Inkling-2-Mini-Unbound

## 出来ること

- Thinking Machines LabのInkling 2 Miniをベースに、拒否動作を除き、v3.1では反復を減らすためのPrime add-onを加えた画像・テキスト対応モデル。モデルカードはTransformers、SGLang、vLLMでの利用を案内している。機能や評価結果は配布者の説明として扱う。

## 目的・背景

- 配布者は、拒否動作の除去や、考え込み・反復の低減を目的として版を重ねたと説明している。v3.1はUnbound v2.1にPrime add-onを加えた版で、v3のadd-onをさらに20ステップ学習したと記載されている。作者は研究、レッドチームや安全性評価、創作、独自のコンテンツ方針を適用する開発を用途として挙げている。

## 収録ファイル

- v3.1のSafetensorsモデル、設定・トークナイザー・チャットテンプレートを掲載。モデルカードにはPrimeアダプターの説明、過去版と評価結果への案内もある。

## 実行条件

- モデルカードはGPUサーバーでTransformers、SGLangまたはvLLMを使う方法を案内し、SGLangの導入・起動例を掲載している。具体的な最低GPU・メモリー条件はここでは確認できない。カードが案内するGGUF配布物は別リポジトリであり、本登録対象はこのSafetensorsモデル。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- カード掲載例では `pip install sglang` の後、`python3 -m sglang.launch_server --model-path "nokeepai/Inkling-2-Mini-Unbound"` でサーバーを起動する。v3.1のPrime add-onを含む版の説明と配布者評価も同じカードに掲載されている。

## 変更履歴

- 2026-12-27: 初回登録
