---
name: "ApexDrama"
genre: "other"
url: "https://github.com/Sxuan-Coder/open-apex-drama"
repo: "Sxuan-Coder/open-apex-drama"
license: "AGPL-3.0"
stars: 959
language: "Dart"
created: "2026-11-06"
updated: "2026-12-26"
forks: 136
open_issues: 9
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 10235
archived: false
flags: ["unverified"]
risk_notes: "READMEはプラットフォームとの未提携、コンテンツの権利は各権利者にあること、インターフェースの変更等で継続利用できない可能性を明記しています。実際の再生可否や各地域での利用条件は確認していません。READMEには学習・研究目的のみ、商用利用禁止とあります。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Manorgw/status/2132177733417632141"]
fetched_at: "2026-12-26T23:44:03.576486+00:00"
---

# ApexDrama

## 出来ること

- READMEによると、短劇の検索・閲覧・再生、投屏、ダウンロードとオフライン再生、視聴履歴等の同期に対応するクライアントです。対応プラットフォームとしてAndroid、iOS、Windows、macOS、Linuxが記載されています。Linuxは実験的対応で、投屏とWebDAV同期は未対応とされています。これらはREADMEの説明であり、独立した実機検証結果ではありません。

## 目的・背景

- READMEは本プロジェクトを非公式の第三者クライアントと説明し、学習・研究目的のみ、商用利用禁止としています。コンテンツの権利は原プラットフォームおよび各権利者に帰属し、インターフェース変更や制限により機能が継続利用できない場合があると記載されています。

## 依存関係

- READMEに記載された主な構成・依存はFlutter、Riverpod、media_kit/mpvです。短劇プラットフォーム向けSDKとしてopenhongguoの自前forkをGit依存で参照すると説明されています。LinuxビルドにはGTK 3、libmpv、Goが必要と記載されています。

## 実行条件

- README記載の要件は、Android 7.0以降、Windows 10/11（x64）、iOS 15.0以降、macOS 13.0以降、Linux x64です。Linuxは実験的対応でGTK 3とlibmpvが必要です。ソースからの基本的な起動手順は `flutter pub get` の後に `flutter run`。各OSのビルドコマンドと追加条件はREADMEの「从源码构建」に記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本手順：`git clone https://github.com/Sxuan-Coder/open-apex-drama.git`、`cd open-apex-drama`、`flutter pub get`、`flutter run`。偽データで起動する場合は `flutter run --dart-define=USE_MOCK=true` とされています。

## 変更履歴

- 2026-12-26: 初回登録
