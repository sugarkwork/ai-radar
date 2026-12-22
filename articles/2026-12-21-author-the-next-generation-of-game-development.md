---
name: "The next generation of game development"
genre: "article"
url: "https://openai.com/index/next-generation-game-development/"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "以下の制作時間・資産数・機能説明はOpenAI記事の報告であり、独立した実測や再現確認ではない。GPT-Adaは記事によるとOpenAI Voyager経由で一部の企業・研究機関に先行提供されており、一般利用の可否は確認できない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/nagi_aiwatch/status/2135038024438444046"]
fetched_at: "2026-12-21T21:25:35.961150+00:00"
---

# The next generation of game development

## テーマ

- GPT-Adaを使ったゲーム制作の事例。特にUnreal Engineのゲーム「Bite Size Town」で、木製の物体を破壊可能な資産として作る工程を紹介する。

## 著者の主張

- OpenAIの記事によると、設計資料をもとに木のアヒルの3Dモデル、16個の大きな塊、37個の小さな破片を作成し、破片間で木目をつなげた。小片を大きな塊にまとめたGeometry Collectionを設定し、Chaos Physics向けの衝突形状とかみつきアニメーションも用意。設計資料を渡して破砕パターンを調整し、形状・テクスチャ・物理設定等を4時間で作ったと説明する。記事は同程度の破砕表現を約600種類の物体にも適用したと報告している。

## 裏取り・注意点

- 記事内の説明から読み取れる工程は、設計資料を用意し、内部構造を含む形状・テクスチャ・材質を作成、破片間の木目を合わせ、Geometry Collectionで小片を大きな塊にまとめ、Chaos Physics用の衝突形状と動きを設定して破砕パターンを調整する、というもの。これは記事の記述を整理した手順で、独立した再現確認ではない。4時間や約600種類という数値もOpenAIの報告。GPT-Adaの提供条件は記事上、Voyager経由の一部企業・研究機関への先行提供。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- OpenAI公式記事「The next generation of game development」。公開日: 2026-12-21。https://openai.com/index/next-generation-game-development/

## 変更履歴

- 2026-12-22: 初回登録
