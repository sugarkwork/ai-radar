---
name: "Rebuilding the global town square from scratch"
genre: "article"
url: "https://blog.x.com/en/engineering/rebuilding-the-global-town-square-from-scratch"
published: "2026-11-04"
flags: ["unverified"]
risk_notes: "手順・構成・効果は記事の著者による説明。第三者による独立検証や、別環境での再現性は未確認。記事中の性能値は記載された測定条件に基づく。"
type: "article"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/wquguru/status/2121562685909389568"]
fetched_at: "2026-12-14T20:44:35.476076+00:00"
---

# Rebuilding the global town square from scratch

## テーマ

- X.comのWebアプリを複数のサーバー構成から単一のアプリへ段階的に移行した設計と、ReactストリーミングSSR、Node.js worker threads、データ転送、性能改善の取り組み。

## 著者の主張

- XのPrincipal Engineer、Yagiz Nizipliは、新アプリがVite、React、Fastify、Platformatic Watt、Relay/GraphQLなどで構成され、Node.js v26のworker threadsで実行されると説明している。利用者向けページはストリーミングSSR、検証済み検索クローラー向けはSuspense境界を解決したHTML、リンクプレビュー用bot向けは本文の描画を省いたメタデータを返す設計を記載。ログアウト時のguest tokenと機能フラグの要求を並行化する、サーバーで取得したGraphQL応答をHTML内にJSONとして一度だけ載せる、クローラー向けHTMLから不要なスクリプトやUIを除く、といった具体策も掲載している。著者は、計測条件を示したラボ測定や本番環境の数値を報告している。

## 裏取り・注意点

- 記事本文で公開日（2026-11-04）、著者、構成、実装上の工夫および測定条件を確認。記事自身が手順と技術説明の出典であり、別の配布物や資料での再現確認は行っていない。性能効果や運用結果は著者の報告として扱い、独立実測とは区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- X公式Engineeringブログ、Yagiz Nizipli「Rebuilding the global town square from scratch」 https://blog.x.com/en/engineering/rebuilding-the-global-town-square-from-scratch

## 変更履歴

- 2026-12-14: 初回登録
