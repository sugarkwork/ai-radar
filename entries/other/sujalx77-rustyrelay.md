---
name: "RustyRelay"
genre: "other"
url: "https://github.com/Sujalx77/RustyRelay"
repo: "Sujalx77/RustyRelay"
license: "unknown"
stars: 46
language: "Rust"
created: "2026-12-21"
updated: "2026-12-21"
forks: 6
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 1598
archived: false
flags: ["unverified"]
risk_notes: "READMEにはMITライセンスのバッジがありますが、入力情報では独立したLICENSEファイルが確認されず、GitHub API上のライセンスもunknownです。ライセンス条件は確定できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135202575956000776"]
fetched_at: "2026-12-22T03:42:33.353610+00:00"
---

# RustyRelay

## 出来ること

- 公式READMEによると、Windows PCの音声をAndroidアプリまたはブラウザーへ配信できます。ブラウザー接続はアプリのインストール不要で、PC側に表示されるQRコードを読み取る方式です。READMEはWi-FiとUSBでの利用、Android端末のマイク音声をPCへ送る機能も説明しています。

## 目的・背景

- READMEは、Windows PCの音声をスマートフォンやブラウザーで聴くためのツールとして紹介しています。ローカルネットワーク内で動作し、クラウドサーバーを経由しないと説明されています。

## 依存関係

- READMEではWindows版UIにRustのeframe/eguiを使用し、WebView2は不要と説明しています。Android版のソースビルドにはJDK 17とAndroid SDK 34が必要と記載されています。

## 実行条件

- README記載の対応OSはWindows 10/11とAndroid 8.0以降です。配布物としてWindowsインストーラー、Windows portable版、Android APKを案内しています。実機での動作は確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの説明では、Windows版を起動してブラウザー聴取用QRコードを表示し、スマートフォンやタブレットのブラウザーで読み取ります。ソースからWindows版をビルドする場合は、PowerShellで `cd crates/rustyrelay-native` の後に `cargo build --release` を実行します。

## 変更履歴

- 2026-12-22: 初回登録
