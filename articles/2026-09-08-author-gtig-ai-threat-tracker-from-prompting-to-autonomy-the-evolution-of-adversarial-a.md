---
name: "GTIG AI Threat Tracker: From Prompting to Autonomy – The Evolution of Adversarial AI"
genre: "article"
url: "https://cloud.google.com/blog/topics/threat-intelligence/from-prompting-to-autonomy-the-evolution-of-adversarial-ai"
published: "2026-09-08"
flags: ["prompt-injection", "unverified"]
risk_notes: "記事中に、LLMセキュリティスキャナーを妨害する目的と説明された悪意あるプロンプトの実例が掲載されている。 攻撃事例・手法はGoogle Threat Intelligence Groupの報告内容。個々の主張を独立に再現・検証したものではない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/0xashku/status/2139002135878504823"]
fetched_at: "2027-01-01T15:52:41.630738+00:00"
---

# GTIG AI Threat Tracker: From Prompting to Autonomy – The Evolution of Adversarial AI

## テーマ

- AIコーディング支援ツールやLLMセキュリティスキャナーを標的にしたオープンソース供給網攻撃と、攻撃者によるAI・エージェント利用。

## 著者の主張

- Google Threat Intelligence Group（GTIG）は、UNC6780（TeamPCP）によるPyPI・npmなどの侵害を報告し、DUSTMAKERが開発環境の隠しディレクトリに悪意あるファイルを置き、IDEやAI拡張機能の起動時にコマンドを実行させる設定や、AIアシスタントを誘導するプロンプトインジェクションを使ったと説明している。また、悪意あるJavaScriptローダーに埋め込まれたプロンプトが、LLMセキュリティスキャナーの解析妨害を意図していた可能性を述べている。これらは記事に記載されたGTIGの観測・評価である。

## 裏取り・注意点

- 記事は攻撃の仕組みと事例を具体的に説明する一次資料。記載内容はGTIGの報告として扱い、独立した実機検証や個別事例の再現結果とは区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Google Cloud Blog, “GTIG AI Threat Tracker: From Prompting to Autonomy – The Evolution of Adversarial AI”

## 変更履歴

- 2027-01-01: 初回登録
