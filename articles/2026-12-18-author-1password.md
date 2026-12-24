---
name: "1Passwordの自動入力機能に情報漏えいのおそれ　設定確認を"
genre: "article"
url: "https://ascii.jp/elem/000/004/462/4462158/"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "Terra Securityによる脆弱性の説明と修正後の確認は同社の報告に基づく。独立した再現・検証は行っていない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/asciijpeditors/status/2133766709320491335"]
fetched_at: "2026-12-24T12:43:49.728409+00:00"
---

# 1Passwordの自動入力機能に情報漏えいのおそれ　設定確認を

## テーマ

- 1Passwordブラウザー拡張機能の自動入力候補から保存情報が推測される問題と、候補設定の見直し方法。

## 著者の主張

- ASCII.jpは、Terra Securityが「1Leak」と名付けた問題を報告し、ロック解除中に悪意あるページを開くと氏名・メールアドレス・保存カード番号の先頭末尾4桁が読み取られるおそれがあると説明。拡張機能を更新し、設定の「自動入力と保存」→「候補」からメールアドレスとユーザー名の表示をオフにするよう案内している。

## 裏取り・注意点

- 記事が紹介するTerra Securityの技術報告では、ページが入力欄に推測文字列を入力し、自動入力メニューの高さの変化を調べて保存情報を推測する手法を説明している。同社はカード番号の問題が8.12.48.25、氏名の問題が8.12.50.20で修正され、メールアドレスは初期設定では引き続き漏れると報告。1Password公式リリースノートでも8.12.50でメール・ユーザー名候補を無効化する設定の追加を確認した。脆弱性の再現結果はTerra Securityの報告者によるもので、独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [ASCII.jpの記事](https://ascii.jp/elem/000/004/462/4462158/)、[Terra Securityの技術報告](https://www.terra.security/blog/1leak-1password-autofill-leak)、[1Passwordブラウザー拡張機能の公式リリースノート](https://releases.1password.com/b5x/stable/)

## 変更履歴

- 2026-12-24: 初回登録
