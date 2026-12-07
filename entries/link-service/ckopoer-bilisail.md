---
name: "BiliSail（哔帆）"
genre: "link-service"
url: "https://github.com/CKopoer/BiliSail"
repo: "CKopoer/BiliSail"
license: "GPL-3.0"
stars: 1086
language: "Dart"
created: "2026-10-06"
updated: "2026-12-07"
forks: 59
open_issues: 5
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 62361
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載はプロジェクト側の説明であり、実用性や各プラットフォームでの動作を独立に検証したものではない。README上でもAndroid実機での実行・再生・ダウンロード・更新、macOSとiOSの実機起動・再生・署名等は未確認とされている。"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/fhwofjow51260/status/2120852942333055374"]
fetched_at: "2026-12-07T06:45:04.700961+00:00"
---

# BiliSail（哔帆）

## 出来ること

- READMEは動画・映画・ライブ・講座の再生、複数タブ閲覧、弾幕、クラウド視聴履歴とローカル再開、ダウンロードとオフライン再生を機能として挙げる。動画カードのホバー時のミュートプレビュー、再生速度調整、DLNA投影も記載されている。DLNAは実機テレビとの互換性が未確認と明記されている。

## 目的・背景

- READMEは、BiliSail（哔帆）を視聴体験に特化したBilibiliのサードパーティークライアントと説明している。Bilibiliとの公式な提携関係はないと記載。

## 依存関係

- Flutter stableを使用し、DartはFlutter SDKに含まれる。依存関係は正確なバージョン指定で、ルートアプリと各パッケージにロックファイルを保持するとREADMEに記載。Windows開発にはVisual Studio 2022のC++デスクトップ開発ワークロード、Windows SDK、PATH上のNuGet CLIが必要。LinuxビルドにはWebKitGTK 4.1開発パッケージが必要。

## 実行条件

- README記載の対象はWindows x64（Windows 10 1809以上）、Windows ARM64（Windows 11以上）、Android arm64（Android 7.0 / API 24以上）、macOS arm64・Intel x64（macOS 13.0以上）、iOS arm64（iOS 15.0以上）、Linux x64（AppImage基準 Ubuntu 24.04、Flatpak Freedesktop 25.08）。ビルドにはプラットフォーム別ツールチェーンが必要で、macOSビルドはmacOSホスト上で実行する。READMEの表にはプラットフォームごとの検証状況も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのWindowsデバッグ手順：`git clone https://github.com/CKopoer/BiliSail.git`、`cd BiliSail`、`.flutter-version`の固定コミットを読み、`tool/setup-flutter-stable.ps1`でFlutter SDKを準備する。続けて`flutter pub get`、`tool/build-download-mux.ps1 -Target windows-x64`、`flutter run -d windows`を実行する。Windowsでは事前にVisual Studio 2022のC++デスクトップ開発ワークロードとWindows SDK、NuGet CLIが必要。

## 変更履歴

- 2026-12-07: 初回登録
