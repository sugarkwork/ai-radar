---
name: "Why I'm Bullish on MCP for 2027"
genre: "mcp-server"
url: "https://x.com/i/article/2125943030158934016"
published: "2026-11-26"
flags: ["unverified"]
risk_notes: "Linear、Notion、Atlassian、Neonの利用数や増加率、および複数クライアントでCode Modeが既定になっているという記述は、この記事では著者の報告として掲載されている。各社の一次発表や対象版での動作は今回独立確認していない。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ganfanren_ai/status/2126615968176894127"]
fetched_at: "2027-01-02T11:23:34.719795+00:00"
---

# Why I'm Bullish on MCP for 2027

## テーマ

- Philipp Schmidが、Model Context Protocol（MCP）の今後について、Code Mode、構造化出力、Agent Skills、Events、Tasks、MCP Appsを紹介し、エージェントの実行環境におけるMCPの役割を論じる技術記事。

## 著者の主張

- 著者は、ツール定義や中間結果がコンテキストを圧迫する問題に対し、サンドボックス内でMCPツールを関数として公開し、1つのスクリプトで呼び出し・加工・集約するCode Modeを説明する。Skillsについては `skill://` URI、frontmatter、SHA-256付きファイルマニフェストを使い、必要時に本文を読み込む流れを示す。EventsではWebhook、push stream、pollの配信方式と、イベントを受けてエージェントを再開する例を記載。さらに、Tasksとの連携や、互換クライアント内にサンドボックス化したHTMLを表示するMCP Appsを紹介し、将来のエージェント基盤ではMCP連携が重要になるとの見方を示している。これらの将来予測、機能評価、製品対応状況は著者の説明・見解として扱う。

## 裏取り・注意点

- 記事は著者本人の技術解説で、Code ModeのTypeScript例、SkillsのJSON例、Eventsの購読・イベントJSON例を掲載しているため、記事そのものを手順・仕様の手がかりとして採用。記事中の例や記述は、独立した実装確認や再現試験を意味しない。利用数・成長率と各クライアントの既定動作に関する記述は著者報告であり、個別の企業発表や対象バージョンの動作は未確認。著者自身も、意図情報の不足、サービス発見の分散、Webhook・Code Mode・埋め込みUIによるプロンプトインジェクション面の拡大を課題として挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Philipp Schmid本人の記事「Why I'm Bullish on MCP for 2027」。公開日と技術記述は記事本文で確認。https://www.philschmid.de/mcp-2027

## 変更履歴

- 2027-01-02: 初回登録
