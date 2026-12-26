---
name: "NectarLink"
genre: "other"
url: "https://github.com/thtbee/nectarlink"
repo: "thtbee/nectarlink"
license: "GPL-3.0"
stars: 10890
language: "Rust"
created: "2026-10-04"
updated: "2026-12-26"
forks: 841
open_issues: 57
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 186742
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明に基づく登録で、機能の実機動作は独立確認していない。READMEではアプリのライセンスを GPL-3.0-or-later、Coreを MPL-2.0 としている一方、GitHub APIのリポジトリライセンス欄は GPL-3.0。対象コンポーネントごとの条件は公式ライセンス資料で確認すること。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2132886906442563589"]
fetched_at: "2026-12-26T07:48:19.173674+00:00"
---

# NectarLink

## 出来ること

- READMEによると、AndroidとWindows 10 (2004以降)/11、Linux、プレビュー版macOS間で、通知・メッセージ・通話、クリップボード、ファイル・写真、画面ミラーリング、PC上でのスマートフォンアプリ利用などを提供する。ローカル優先、エンドツーエンド暗号化、アカウント不要・クラウド不使用とも説明されている。機能の効果は作者の説明であり、独立した動作確認はない。

## 目的・背景

- 作者は、通知とメッセージ用のPhone Link、クリップボード用のKDE Connect、ファイル転送用のLocalSendを併用していた不便さから、機能をまとめたアプリを作ったとREADMEで説明している。

## 依存関係

- READMEのLinux導入手順は、Ubuntu 24.04以降、Debian 13、Fedora 40以降などで対応パッケージを選び、必要な依存関係をインストールすると説明している。詳細な依存パッケージ一覧は提示されたREADME抜粋にない。

## 実行条件

- README記載の条件: Windowsは10 (2004以降) または11、x64または対応するARM64。Linuxはx86_64またはARM64で、Ubuntu 24.04以降、Debian 13、Fedora 40以降など。macOSは14.4以降（プレビュー）。Androidは8.0以降。スマートフォンとPCのペアリングにはQRコード、近くのデバイス一覧と6桁コード、またはUSB/ADBを使える。Wireless debuggingを有効にすると一部の高度な機能を利用できるとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、PCとAndroidの両方にアプリをインストールし、PC側のセットアップ画面に出るQRコードをスマートフォンで読み取る（または近くのデバイス一覧から選んで6桁コードを照合する）。共有したい機能ごとに許可を設定する。一部機能にはスマートフォン側でWireless debuggingを一度設定する。

## 変更履歴

- 2026-12-26: 初回登録
