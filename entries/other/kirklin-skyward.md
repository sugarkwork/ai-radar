---
name: "Skyward"
genre: "other"
url: "https://github.com/kirklin/skyward"
flags: ["unverified"]
risk_notes: "Recovery中のadbは端末側の認証不要でrootシェルにアクセスできる。READMEによれば設定で無効化可能。ブートローダーの事前解錠が必要。構築中の18機種は実機未確認と作者が明記している。"
repo: "kirklin/skyward"
stars: 781
forks: 334
open_issues: 71
size_kb: 42326
language: "Rust"
created: "2026-10-25"
updated: "2026-12-12"
archived: false
license: "AGPL-3.0"
commits_30d: 40
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Ryrenz/status/2123388070338740349"]
fetched_at: "2026-12-25T02:00:09.066139+00:00"
---

# Skyward

## 出来ること

- Rust製のAndroid Recovery。デュアルブート、データ復号、パッケージ導入、バックアップと復元、ファイル管理、root端末、オンライン更新を備えるとREADMEに記載。対応端末表にはXiaomi 17 Ultra、13 Ultra、15 Pro、REDMI K60 Proのテスト済みシステム版が掲載されている。

## 目的・背景

- Xiaomi・REDMI端末向けに、Recovery上でシステム管理や切り替えを行う。作者によれば、切り替え時は次に起動するスロットのbootとinit_bootのみを書き換え、各手順を/metadataに先に記録する。電源断後は次回のRecovery起動時に切り替えを完了する設計。

## 依存関係

- インストールスクリプトは7za、zstd、unzip、avbctl、resetpropを利用するとREADMEに記載。導入時の手順にはunzipとfastbootが登場する。バージョン要件は添付READMEでは不明。

## 実行条件

- ブートローダーの解錠が必要。端末の機種・コードネームに合うリリースを選ぶ。構築中の機種は実機未確認。Recovery中のadbは認証不要のrootシェルを提供するため、端末とUSBケーブルを持つ第三者がストレージにアクセスできる。設定のadb debuggingで無効化でき、sideload、ファイル転送、fastbootは引き続き利用できるとされる。

対応言語: UIは簡体字中国語、繁体字中国語、英語、トルコ語、ロシア語、ウクライナ語、スペイン語、ブラジルポルトガル語、インドネシア語、ベトナム語、ドイツ語、フランス語、イタリア語、ポーランド語、日本語。（出典: https://github.com/kirklin/skyward）
日本語対応: 日本語はUI対応言語に含まれる。システム言語が対応していれば起動時に使用する。（出典: https://github.com/kirklin/skyward）

## 最短手順

- READMEに従い、対応機種のReleasesからZIPを取得し、SHA256SUMSで照合して展開する。端末をfastbootモードにし、実行中のスロットのrecoveryパーティションへ同梱イメージを書き込み、recoveryへ再起動する。以後はSettingsのSkyward updateからWi-Fi経由で更新できると作者は説明している。

## 変更履歴

- 2026-12-25: 初回登録
