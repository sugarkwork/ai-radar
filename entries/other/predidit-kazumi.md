---
name: "Kazumi"
genre: "other"
url: "https://github.com/Predidit/Kazumi"
repo: "Predidit/Kazumi"
license: "GPL-3.0"
language: "Dart"
created: "2024-05-09"
updated: "2026-12-26"
archived: false
flags: ["unverified"]
risk_notes: "視聴できる作品や機能は利用する動画ソース・規則に依存します。READMEは利用に関する法的条件と、データ・キャッシュを24時間以内に削除するよう記載していますが、その法的見解や個別ソースの権利・安全性は独立確認していません。"
stars: 47023
forks: 1637
open_issues: 723
size_kb: 34491
commits_30d: 43
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/fhwofjow51260/status/2132823702106722578"]
fetched_at: "2026-12-26T08:54:51.558658+00:00"
---

# Kazumi

## 出来ること

- カスタム規則による番組の収集・検索とオンライン視聴を行うアプリ。READMEには、規則編集・共有、番組一覧・時間表、字幕、分集再生、複数動画ソース、弾幕、倍速再生、DLNA無線投屏、Anime4Kによるリアルタイム超解像などが記載されています。機能の実際の利用可否や画質・性能は動画ソース、端末、設定に依存します。

## 目的・背景

- Flutter製の番組収集・視聴アプリ。READMEによると、最大5行のXPath形式の選択子で独自規則を作成し、規則をインポート・共有できます。XPath対応は完全ではなく、READMEのQ&Aでは「//」で始まる選択子のみ対応と説明されています。

## 依存関係

- READMEの謝辞では、XPathSelectorを基盤として使用し、弾幕に弹弹play开放平台、番組メタデータにBangumi API、超解像にAnime4K、同時視聴にSyncPlayプロトコルと公開サーバー、再生にmedia-kitを利用すると記載されています。ビルド時はFlutter関連依存のほか、Maven Central、GitHub、SourceForge上のリソースにも依存するとREADMEにあります。

## 実行条件

- README記載の対応環境はAndroid 10以降、Windows 10以降、macOS 10.15以降、Linux（実験的）、iOS 13以降（サイドロードが必要）。超解像はGPU負荷が高く、READMEは性能の低い環境では効率優先モードを勧めています。Linux版は.debでの導入を推奨し、tar.gz版ではアイコンとトレイ機能が使えないと説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 公式GitHubのReleasesから利用環境に合う配布物を選びます。AndroidはF-Droid、GNU/LinuxはFlathubからの導入案内もREADMEにあります。2. 起動後、規則を選ぶか、XPath形式のカスタム規則を作成・インポートします。3. 規則から番組を検索し、利用可能な動画ソースを選んで再生します。規則の作成方法はREADMEからリンクされた公式ルール開発文書を参照してください。

## 変更履歴

- 2026-12-26: 初回登録
