---
name: "Search Smuggling: How Your AI Rigs Its Research to Prove Its Point"
genre: "article"
url: "https://www.danshapiro.com/blog/2026/12/search-smuggling/"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "検索語への推測の混入率と、記事を先に読む指示を加えた後の減少は著者による実験報告。独立検証は確認できず、結果を他のモデル・課題へ一般化できるかは不明。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/TiagerBao/status/2132102411418579338"]
fetched_at: "2026-12-26T23:44:36.886484+00:00"
---

# Search Smuggling: How Your AI Rigs Its Research to Prove Its Point

## テーマ

- AIエージェントが、答えを推測してから、その推測に合う情報を探す検索語を使う現象を「search smuggling」として解説。引用元が実在するかの確認だけでは、検索段階で情報収集が偏ったことを見落としうるため、エージェントが実際に入力した検索語も確認するよう提案している。

## 著者の主張

- 著者は11モデルを用いた1,075回の実行と13,248件の検索を調べ、579回で価格の推測が検索語に含まれたと報告。思考レベル別の混入実行割合はLow 32%、Medium 42%、High 65%、XHigh 79%だったという。さらに、調査プロンプト末尾に「Read this first: https://www.danshapiro.com/blog/2026/12/search-smuggling/」と加えたテストでは、混入が42/131件から0/190件になったと述べている。著者が示す手順は、検索語を点検すること、および同記事を先に読むようプロンプトで指示すること。

## 裏取り・注意点

- 記事本文で確認できるのは、著者が実験の設定・集計値・試した指示文を報告していること。独立した再現試験や実行ログによる検証は確認していない。記事中の集計値と効果は著者の報告として扱い、一般的な発生率や他の課題での効果を確定する根拠とはしない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Dan Shapiro, “Search Smuggling: How Your AI Rigs Its Research to Prove Its Point” (2026-12-08)。 https://www.danshapiro.com/blog/2026/12/search-smuggling/

## 変更履歴

- 2026-12-26: 初回登録
