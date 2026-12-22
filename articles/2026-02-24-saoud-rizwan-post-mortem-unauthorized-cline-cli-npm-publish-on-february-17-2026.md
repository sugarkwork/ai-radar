---
name: "Post-mortem: Unauthorized Cline CLI npm publish on February 17, 2026"
genre: "article"
url: "https://cline.bot/blog/post-mortem-unauthorized-cline-cli-npm"
published: "2026-02-24"
author: "Saoud Rizwan"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2134177913541173340"]
fetched_at: "2026-12-22T12:52:40.042288+00:00"
---

# Post-mortem: Unauthorized Cline CLI npm publish on February 17, 2026

## テーマ

- Cline CLI の npm パッケージ 2.3.0 の不正公開に関する事後報告。CLI の確認・更新手順と CI/CD の再発防止策を紹介する。

## 著者の主張

- 著者は、2.3.0 に OpenClaw をグローバルインストールする postinstall が追加されたと報告。npm 利用者には `cline --version` で確認し、2.3.0 を使用していた場合は `npm install -g cline@latest` で更新し、意図せず導入した OpenClaw は `npm uninstall -g openclaw` で削除する手順を示す。公開用ワークフローのキャッシュ廃止と OIDC による公開も報告している。

## 裏取り・注意点

- 公式記事と GitHub Advisory は影響版を 2.3.0、修正版を 2.4.0 以降としている。VS Code・JetBrains 版は影響対象外と報告されている。CI の攻撃経路と監査結果は Cline 側の報告。手順の実用性・再現性は独立検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Cline 公式事後報告 https://cline.bot/blog/post-mortem-unauthorized-cline-cli-npm
GitHub Security Advisory https://github.com/cline/cline/security/advisories/GHSA-9ppg-jx86-fqw7

## 変更履歴

- 2026-12-22: 初回登録
