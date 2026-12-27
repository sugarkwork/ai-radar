---
name: "WCLab"
genre: "other"
url: "https://github.com/huami1314/WCLab"
repo: "huami1314/WCLab"
license: "GPL-3.0"
stars: 1321
language: "Swift"
created: "2026-12-06"
updated: "2026-12-16"
forks: 58
open_issues: 29
commits_30d: 41
commit_cadence: "daily"
commits_90d: 41
size_kb: 570
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明と互換性は作者の記述であり、独立した実機検証は未実施。操作前のWeChat終了とデータのバックアップがREADMEで案内されている。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RoundtableSpace/status/2131822644043661590"]
fetched_at: "2026-12-27T08:55:51.356765+00:00"
---

# WCLab

## 出来ること

- iPhone上でWeChatのローカル実験キャッシュを変更し、実験項目を切り替えるアプリ。READMEでは、設定のインポート・エクスポート、アカウントの実験キーの閲覧・編集、書き込み前の自動バックアップ（最大15件）、復元、複数アカウントやアプリ複製への対応を説明している。変更前にWeChatを完全に終了するよう案内している。

## 目的・背景

- WeChatの実験キャッシュを端末上で切り替えることを目的とする。READMEによると、アプリはWeChatへの注入や再署名、脱獄を必要とせず、ローカルの実験キャッシュを変更する。

## 依存関係

- ビルドにはXcode、XcodeGen、ldidが必要とREADMEに記載。ldidは`brew install ldid`で導入する手順が示されている。

## 実行条件

- READMEではアプリの最低要件をiOS 16.0としている。サイドロード版はiOS 16以降で、既定のhotd0g経路にはiCloud Driveが利用可能なことが必要と説明。TrollStore版はインストール可能なTrollStore環境が必要とされる。これらの互換性・動作説明は作者の記述。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、GitHub Releasesからサイドロード用`.ipa`またはTrollStore用`.tipa`を取得してインストールする。ビルドする場合はXcode、XcodeGen、ldidを用意し、`.github/scripts/build-ipa.sh`を実行する。利用時はWeChatを完全終了してから設定を書き込み、変更前にバックアップするよう案内されている。

## 変更履歴

- 2026-12-27: 初回登録
