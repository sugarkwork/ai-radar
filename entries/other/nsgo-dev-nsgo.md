---
name: "NSGo"
genre: "other"
url: "https://github.com/nsgo-dev/nsgo"
repo: "nsgo-dev/nsgo"
flags: ["unverified"]
risk_notes: "初期段階でAPIは安定していないとREADMEに記載。 GitHub APIでライセンスを確認できていません。"
stars: 942
forks: 66
open_issues: 166
size_kb: 141037
language: "Go"
created: "2026-10-21"
updated: "2026-12-03"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Ryrenz/status/2120519165517684847"]
fetched_at: "2026-12-03T11:15:12.651800+00:00"
---

# NSGo

## 出来ること

- Goをバックエンドとして、アプリのロジック、リアクティブグラフ、レイアウトを実行し、各プラットフォームのネイティブUIで描画するクロスプラットフォームUIエンジン。macOS、iOS、tvOS、watchOS、Android、Windows、Linux、Webに対応するとREADMEに記載。HarmonyOSはプレビュー、WeChat・QQ・Alipay・Douyinのミニプログラムは実験的対応。コンポーネント、プラットフォームサービス、ローカライズ、TSXアプリ、ユーザー操作を模したテスト、ホットリロードやパッケージ化用の`nsgo`ツールも紹介されている。

## 目的・背景

- Native Shell（NSH）の設計に沿い、Rustを書かずに同様のモデルを使いたいチーム向けとREADMEは説明している。

## 依存関係

- Go 1.27.3以降が必要。iOS、tvOS、watchOS向けにはXcodeが必要。READMEによると、Android SDK、JDK、GTK、Windowsツールチェーンは不要。

## 実行条件

- ビルド・実行可能な対象は環境によって異なる。READMEは`nsgo doctor`で、このマシンでビルド・実行できる対象と、他の対象に不足しているものを確認する手順を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Go 1.27.3以降を用意し、macOSでは`brew install nsgo-dev/tap/nsgo`、またはmacOS/Linuxでは`curl -fsSL https://nsgo.dev/install.sh | sh`でインストールする。`nsgo init -module example.com/hello hello`でアプリを作成し、`cd hello`の後に`nsgo dev`で起動する。別対象を実行する場合は`nsgo dev -target web`などを指定する。

## 変更履歴

- 2026-12-04: 初回登録
