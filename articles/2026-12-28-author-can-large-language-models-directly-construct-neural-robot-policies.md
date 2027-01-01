---
name: "Can Large Language Models Directly Construct Neural Robot Policies?"
genre: "article"
url: "https://arxiv.org/abs/2612.45610"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "評価値は論文著者の報告であり、独立した再現・実機検証は確認していない。LIBEROベンチマーク上の結果を実環境での性能として扱わないこと。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/arnaudmercier/status/2138963604988723557"]
fetched_at: "2027-01-01T13:40:34.938683+00:00"
---

# Can Large Language Models Directly Construct Neural Robot Policies?

## テーマ

- LLMが重み空間プログラミング（WSP）でニューラルロボット方策を直接構築できるかを扱う。

## 著者の主張

- 著者らはLAW（LLM Authors Weights）を提案し、LLMがタスク指示と開発環境を使ってネットワーク構造とパラメータを設計し、実行トレースを見ながら反復改良すると説明している。勾配ベースの方策学習なしで構築し、推論時にはLLMを必要としないとしている。著者報告では、公式LIBEROの40タスクで最良のANN方策が平均成功率91.60%、SNN方策が94.25%。LIBERO-Plusでは視点や指示の変更で性能が低下する一方、新しい物体配置やロボット初期状態には対応したと述べている。

## 裏取り・注意点

- arXivの書誌情報と要旨で論文タイトル、著者、公開日、手法の概要および報告された評価値を確認した。数値と効果は論文著者によるベンチマーク報告であり、独立実測や実機での再現を確認したものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.45610

## 変更履歴

- 2027-01-01: 初回登録
