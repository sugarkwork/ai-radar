---
name: "Halo2Shell: HaloPSAへの未認証攻撃の技術分析と緩和・侵害確認手順"
genre: "article"
url: "https://www.huntress.com/blog/halo2shell-halopsa"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "攻撃経路の説明は公開されたPoCの静的解析と研究者の説明に基づき、HuntressはPoCをラボで実行していないと明記している。/api/kbarticle/vote はWAF規則から推定された代替経路で、記事中でも確認が必要とされる。IOCは静的解析由来で、記事はそれらが実際の攻撃で観測されたものではなく、変更も容易と説明している。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2137754094597259755"]
fetched_at: "2027-01-01T17:59:05.111881+00:00"
---

# Halo2Shell: HaloPSAへの未認証攻撃の技術分析と緩和・侵害確認手順

## テーマ

- HaloPSAを標的とするHalo2Shellの攻撃経路と、自己ホスト環境の緩和・侵害確認。

## 著者の主張

- Huntressは、未認証リクエストからSQL実行、管理者APIキー作成、メールテンプレートのプレビューを介したコード実行、IISアプリケーションプール権限からSYSTEMへの昇格に至る攻撃経路を説明する。記事によれば、2026年12月28日に1組織への限定的な悪用を観測し、自己ホスト環境の確認事項として、不審なAPIアプリケーション、管理者パスワード変更、IISログ上の特定リクエスト、プロセスの連鎖を挙げている。緩和策として、HaloPSAの停止、Halo提供のWAF規則適用、サーバーとIISログの保全、修正版適用前後の確認、侵害時の資格情報ローテーションを提案している。

## 裏取り・注意点

- 記事本文は攻撃経路の説明が研究者の記述とHuntressによる公開コードの静的解析を組み合わせたもので、PoCをラボで実行していないと明記する。/api/kbarticle/vote の経路はHaloのWAF規則から示唆されるものとして扱われ、記事中でも確認が必要とされる。IOCは静的解析に基づき、実際に観測された指標とは区別される。侵害確認の手順と緩和策は記事に記載された案内であり、ここでは独立した環境で再現・検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Huntress, “Public ‘Halo2Shell’ Exploit Gives Unauthenticated Attackers SYSTEM Access on HaloPSA Servers” — https://www.huntress.com/blog/halo2shell-halopsa

## 変更履歴

- 2027-01-01: 初回登録
