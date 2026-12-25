---
name: "authentik"
genre: "other"
url: "https://github.com/goauthentik/authentik"
flags: ["unverified"]
risk_notes: "READMEはMIT、CC BY-SA 4.0、Enterprise Licenseを個別に表示している。各ライセンスの適用範囲と詳細条件は添付READMEだけでは確定できない。具体的なハードウェア要件と依存ソフトウェアのバージョンも不明。 GitHub APIでライセンスを確認できていません。"
repo: "goauthentik/authentik"
stars: 26772
forks: 2203
open_issues: 1060
size_kb: 815440
language: "Python"
created: "2019-12-30"
updated: "2026-12-25"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136138079618408911"]
fetched_at: "2026-12-25T05:21:00.793454+00:00"
---

# authentik

## 出来ること

- セルフホスト可能なIdentity Provider（IdP）。SAML、OAuth2/OIDC、LDAP、RADIUSをサポートするとREADMEに記載されている。

## 目的・背景

- 小規模なラボから大規模な本番クラスターまでのSSOを想定した認証基盤。組織向けのEnterprise提供もある。

## 依存関係

- READMEにはDocker Compose、Kubernetes（Helm Chart）、AWS CloudFormation、DigitalOcean Marketplaceによる導入方法が掲載されている。必須依存ソフトウェアの詳細な一覧は記載されていない。

## 実行条件

- READMEは小規模・テスト環境にDocker Compose、大規模環境にKubernetes（Helm Chart）を推奨している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのDocker Compose向け公式導入文書（https://docs.goauthentik.io/docs/install-config/install/docker-compose/）を開き、対象環境の手順に従う。大規模環境向けには https://docs.goauthentik.io/docs/install-config/install/kubernetes/ が案内されている。

## 変更履歴

- 2026-12-25: 初回登録
