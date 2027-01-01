---
name: "Radeon Cloud Token Factory ガイド"
genre: "article"
url: "https://amd-aim.github.io/radeon-cloud-docs/guides/token-factory/"
published: "2026-12-26"
flags: ["unverified"]
risk_notes: "投稿記載のモデル名や「全て画像対応」「約1Mコンテキスト」は公式ガイド本文だけでは一括確認できず、モデル一覧は変動すると公式資料に記載。利用上限には典型値とアカウント単位の別制限があり、投稿の数値を固定仕様として扱えない。無料枠はポイント計上の上限付きで、公式規約上、試用・開発向けかつ本番利用不可・アクセス再販不可。公式規約ではプロンプトと出力を含むAPIリクエストを記録すると説明している。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/OLDPANN/status/2137852237737279723"]
fetched_at: "2026-12-31T23:30:31.106197+00:00"
---

# Radeon Cloud Token Factory ガイド

## テーマ

- AMD Radeon CloudのToken Factoryを使い、GPUインスタンスを起動せずにホスト済みモデルをAPI経由で呼び出すための公式ガイド。中国サイト限定。

## 著者の主張

- AMDの公式ガイドは、Token FactoryがRadeon GPU上のモデルをOpenAI互換APIで提供し、Anthropic Messages APIにも対応すると説明。APIキーとBase URLを取得して、OpenAI SDK、LangChain、Cherry Studioなどから利用する手順を掲載している。利用量はptsで計上され、日次上限が北京時間の00:00にリセットされる。

## 裏取り・注意点

- 公式資料で確認できた手順は、コンソールへのサインイン、Token FactoryでのAPIキー取得、モデルIDの指定、API呼び出し、GET /v1/modelsによる一覧取得。モデル一覧は変動するとされ、投稿の列挙内容や各モデルの画像対応・コンテキスト長は、ガイド本文だけでは確定できない。公式レート制限資料にはAPIキー単位の典型値として30 RPM・同時8件、IP単位120 RPMのほか、アカウント単位20 RPMの別制限も記載されているため、投稿の値だけでは実際の上限を表しきれない。公式規約では無料の試用・開発サービスで、本番利用・アクセス再販は不可。プロンプトとモデル出力を含むAPIリクエストの記録についても規約に説明がある。記事記載の操作手順を独立に実行検証したものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Token Factory公式ガイド](https://amd-aim.github.io/radeon-cloud-docs/guides/token-factory/)（手順、API互換性、制限、利用条件、最終更新日）
[公式レート制限資料](https://amd-aim.github.io/radeon-cloud-docs/api/rate-limits/)（典型値とアカウント単位の制限）
[公式API利用規約](https://amd-aim.github.io/radeon-cloud-docs/api/terms/)（試用用途、再販禁止、記録されるデータ）

## 変更履歴

- 2027-01-01: 初回登録
