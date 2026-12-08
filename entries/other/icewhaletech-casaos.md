---
name: "CasaOS"
genre: "other"
url: "https://github.com/IceWhaleTech/CasaOS"
repo: "IceWhaleTech/CasaOS"
license: "Apache-2.0"
stars: 37823
language: "Go"
created: "2021-09-26"
updated: "2026-11-17"
forks: 2233
open_issues: 849
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 181044
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「30分で構築」「月42ドルの節約」や、Netflix・Google Photos・Dropbox・1Passwordの代替としての効果はREADMEで確認できない。ImmichとVaultwardenの掲載もREADMEでは確認できない。"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/ruyi3699/status/2121015936274571588"]
fetched_at: "2026-12-08T18:40:08.149721+00:00"
---

# CasaOS

## 出来ること

- 公式READMEは、ホーム向けUI、アプリストアからのワンクリックインストール、Dockerアプリの導入、ドライブ・ファイル管理などを機能として挙げている。例としてNextcloud、HomeAssistant、AdGuard、Jellyfinを記載し、Dockerエコシステムから多数のアプリを導入できるとしている。出典: https://github.com/IceWhaleTech/CasaOS

## 目的・背景

- 公式READMEによると、CasaOSは個人や小規模組織向けの低コストなデータセンターを構想し、データの保管・管理やスマートデバイスとの接続を目指したと開発チームが説明している。これは開発チームの説明であり、実現効果の独立検証ではない。出典: https://github.com/IceWhaleTech/CasaOS

## 依存関係

- README掲載のインストール手順ではwgetまたはcurlとsudoを使う。アプリ導入についてはDockerアプリの導入機能が説明されているが、個別アプリの依存関係や必要な構成はREADMEから確認できない。出典: https://github.com/IceWhaleTech/CasaOS

## 実行条件

- README記載のハードウェア互換性はamd64/x86-64、arm64、armv7。公式サポート対象はDebian 12、Ubuntu Server 20.04、Raspberry Pi OS。コミュニティサポート対象としてElementary 6.1、Armbian 22.04、Alpine、OpenWrt、ArchLinuxも挙げており、Alpine、OpenWrt、ArchLinuxは十分にテストされていないと記載している。出典: https://github.com/IceWhaleTech/CasaOS

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の手順: 対応システムを新規インストールし、端末で `curl -fsSL https://get.casaos.io | sudo bash` または `wget -qO- https://get.casaos.io | sudo bash` を実行する。これは公式README掲載手順の転記で、今回の環境での実行確認はしていない。出典: https://github.com/IceWhaleTech/CasaOS

## 変更履歴

- 2026-12-08: 初回登録
