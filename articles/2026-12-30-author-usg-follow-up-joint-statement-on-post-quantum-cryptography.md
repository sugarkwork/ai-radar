---
name: "USG Follow-Up Joint Statement on Post-Quantum Cryptography"
genre: "article"
url: "https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/"
published: "2026-12-30"
flags: ["unverified"]
risk_notes: "声明は、機微情報やシステムの保護に使われる対象方式をPQCへ迅速に移行するよう勧告している。暗号方式全般を直ちに使用禁止とする記述ではない。また、DSA・非推奨DH群・ペアリングベース暗号は「最も脆弱」として即時緩和を勧告し、楕円曲線暗号は迅速な移行を勧告している。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/kodam/status/2138482752546861531"]
fetched_at: "2026-12-31T11:49:56.824883+00:00"
---

# USG Follow-Up Joint Statement on Post-Quantum Cryptography

## テーマ

- 米国政府機関による、耐量子暗号（PQC）への移行を優先すべき暗号方式と移行の優先付けに関する共同声明。

## 著者の主張

- 声明は、機微情報の保護に使われる方式のうち、DSA、非推奨Diffie–Hellmanグループ（IKE groups 22・23・24など）、楕円曲線ペアリング暗号、P-384またはP-521以外の素体楕円曲線暗号（EC DH P-256、EC DSA P-256、Ed25519など）について、PQCへの迅速な移行を勧告している。DSA、非推奨DH群、ペアリングベース暗号は「最も脆弱」として即時の緩和策を勧告し、楕円曲線暗号はNSA・NIST・CISAの指針に沿った迅速な移行を勧めている。高価値資産、長期機密性、認証・信頼基盤の鍵、攻撃への露出、移行に要する時間も優先順位付けの要素として挙げている。

## 裏取り・注意点

- 対象方式と推奨の強さは声明本文で確認できる。投稿の「非推奨」は、声明の「PQCへ迅速に移行すべき」という勧告を指すと読むのが正確で、Ed25519を含む全用途で即時禁止するという内容ではない。声明は対象を機微情報・システムの保護に使われる場合として記述している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 一次資料：NSA掲載の共同声明（ODNI・ONCD・NSA・CISA・NIST）。2026-12-30公開。

## 変更履歴

- 2026-12-31: 初回登録
