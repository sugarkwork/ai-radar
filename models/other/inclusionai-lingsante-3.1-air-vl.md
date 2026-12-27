---
name: "LingSante-3.1-air-VL"
genre: "other"
url: "https://huggingface.co/inclusionAI/LingSante-3.1-air-VL"
model: "inclusionAI/LingSante-3.1-air-VL"
license: "mit"
downloads: 4784
likes: 141
created: "2026-11-19"
updated: "2026-11-22"
flags: []
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/NFT_Chen/status/2124558989631574133"]
fetched_at: "2026-12-27T03:53:03Z"
---

# LingSante-3.1-air-VL

## 出来ること

- モデルカードでは、画像とテキストを入力し、医療画像の理解・レポート生成、皮膚や食事画像などの評価、医療検索と根拠統合、ツール利用やGUIエージェント開発に使えると説明している。検索・ツール利用・GUI操作には、ツール提供や状態管理、操作の検証を行う外部環境が必要。ベンチマーク結果は作者側の評価であり、臨床上の有効性を示すものではない。

## 目的・背景

- 作者は、実環境の医療向け研究モデルとして公開したと説明している。モデルカードには、医療画像レポート、マルチモーダル健康評価、医療検索・根拠統合、医療GUIエージェントを重点領域として記載。医療機器ではなく、診断・処方・治療判断・トリアージを単独で行わせないよう注意を促している。

## 収録ファイル

- Hugging Faceのモデル配布ページ。Safetensors形式の重みが掲載されている。ページ表示のモデル規模は125B params。

## 実行条件

- モデルカードのSGLang例は4×141GB級GPU、tensor parallel 4、256K contextの構成。8×80GB H100/H800ではtensor parallel 8とする記載もある。vLLMの導入手順とサーバー起動例も掲載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのQuickstartに、SGLang用Dockerイメージの取得、モデルサーバー起動、OpenAI互換のchat completions APIから画像とテキストを送る例がある。別節にvLLM用環境準備、サーバー起動、クライアント呼び出し例も掲載。

## 変更履歴

- 2026-12-27: 初回登録
