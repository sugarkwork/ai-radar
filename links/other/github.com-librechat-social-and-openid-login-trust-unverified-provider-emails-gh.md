---
name: "LibreChat: Social and OpenID login trust unverified provider emails (GHSA-mwcv-vvc2-f95v)"
genre: "other"
url: "https://github.com/LibreChat-AI/LibreChat/security/advisories/GHSA-mwcv-vvc2-f95v"
pricing: "free"
pricing_detail: "公開アドバイザリの閲覧に料金記載なし。LibreChat本体や関連サービスの料金を示すものではない。"
signup_required: false
flags: ["unverified"]
risk_notes: "アドバイザリは、実プロバイダーではなくモックを使った再現結果を記載し、実環境での影響はプロバイダーとアカウント連携方法に依存すると説明している。LibreChat公式READMEも確認したが、この脆弱性の説明はREADMEにはなく、詳細は本アドバイザリを参照。"
type: "link"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2138571877903978842"]
fetched_at: "2027-01-02T08:17:13Z"
---

# LibreChat: Social and OpenID login trust unverified provider emails (GHSA-mwcv-vvc2-f95v)

## 目的

- LibreChatのDiscordソーシャルログインおよびOpenIDログインにおける、未検証メールアドレスの信頼に関する脆弱性と修正情報を確認するための公式アドバイザリ。

## 何ができるか

- 公式アドバイザリは、影響バージョンを0.9.0未満、修正版を0.9.0と記載。Discord/OpenIDプロバイダーが確認していないメールアドレスを既存アカウントとの照合や連携に使うケースを説明している。公開された検証はモックプロバイダーを用いたもので、実際の影響はプロバイダーやアカウント連携条件に依存するとアドバイザリ自身が注記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 料金

- アドバイザリの閲覧に料金記載なし。

## 登録の要否

- アドバイザリ本文の閲覧にGitHubへのログインは不要。

## 変更履歴

- 2027-01-02: 初回登録
