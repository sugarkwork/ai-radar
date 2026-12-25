---
name: "Oh My Android"
genre: "mcp-server"
url: "https://github.com/ateymoori/oh-my-android"
repo: "ateymoori/oh-my-android"
license: "MIT"
stars: 173
language: "Swift"
created: "2026-09-24"
updated: "2026-12-24"
forks: 17
open_issues: 5
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 25
size_kb: 10267
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2123672702107971716"]
fetched_at: "2026-12-25T11:44:29.896530+00:00"
---

# Oh My Android

## 出来ること

- READMEによると、Androidエミュレーターと実機をGUIで操作し、ダークモード、文字・表示サイズ、言語・ロケール、TalkBack、ネットワーク状態などを切り替えられる。レイアウトをdpで計測し、Figmaの画像と重ねて比較する機能や、デバッグビルドのSharedPreferences・SQLite閲覧も記載されている。MCPサーバーは18ツールを提供し、エージェントからエミュレーターのスクリーンショット取得、タップ、設定変更などを行えるとREADMEは説明している。

## 目的・背景

- READMEでは、アプリ画面の確認で繰り返し必要になる端末設定やadb操作を、エミュレーターの横に置く常時表示パネルにまとめる目的を説明している。

## 依存関係

- Android SDKが必要。READMEはAndroid Studioまたはandroid-commandlinetoolsで導入でき、アプリがSDKを自動検出すると説明している。

## 実行条件

- README記載の条件はmacOS 26 Tahoe以降、Apple silicon、既存のAndroid SDK。エミュレーターおよび実機に対応すると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Homebrewで `brew install --cask ateymoori/tap/oh-my-android` を実行する。READMEにはGitHub Releasesから署名・公証済みzipを入手してApplicationsへ移す手順もある。

## 変更履歴

- 2026-12-25: 初回登録
