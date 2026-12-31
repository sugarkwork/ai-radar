---
name: "jev-use"
genre: "agent-framework"
url: "https://github.com/savka777/jev-use"
flags: ["unverified"]
risk_notes: "README記載の機能・手順について、実機での動作や再現性は独立に確認していません。投稿にある「135星」は取得時点の値で、現在値を示すものではありません。"
repo: "savka777/jev-use"
stars: 135
forks: 19
open_issues: 1
size_kb: 274
language: "Swift"
created: "2026-09-19"
updated: "2026-09-21"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/GitTrend0x/status/2138266638034018400"]
fetched_at: "2026-12-31T12:28:11.833225+00:00"
---

# jev-use

## 出来ること

- macOSで音声またはテキストによるPC操作を行うアプリ。READMEによると、前面アプリのアクセシビリティツリーから画面要素を読み取り、Jevが次の操作と対象を選択し、macOS上で実行します。実行後に画面を再読込して結果を確認し、DONE・BLOCKED・WAITまで処理を繰り返す構成です。スクリーンショットは使わないと説明されています。低信頼度の操作や破壊的な操作では、実行を止めて確認を求めるとREADMEにあります。これらは作者の説明であり、実機での動作は未確認です。

## 目的・背景

- 音声やテキストでmacOSアプリを操作するためのツールです。READMEでは、個別アプリ向けのコードを用意せず、アクセシビリティツリー上の要素を使って操作対象を選ぶ方式を説明しています。

## 依存関係

- README記載では外部依存関係はありません。セットアップにはmacOS 14.2以降、Xcode、TypeSafe APIキーが必要です。音声認識にはApple Speechを使い、音声処理がオンラインで行われる場合があると説明されています。

## 実行条件

- README記載の対応環境はmacOS 14.2以降です。`bash build.sh`でビルドし、`open "$HOME/Applications/Desktop Voice.app"`で起動する手順が示されています。初期設定でTypeSafe APIキーを保存し、アクセシビリティ、マイク、音声認識の許可が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. macOS 14.2以降とXcodeを用意します。
2. リポジトリで`bash build.sh`を実行し、`open "$HOME/Applications/Desktop Voice.app"`で起動します。
3. 初期設定でTypeSafe APIキーを保存し、アクセシビリティ、マイク、音声認識を許可します。
4. Control–Option–Spaceを押しながら話し、キーを離して指示を送ります。ウィジェットへのテキスト入力や、シェルから`scripts/say.sh "Open Finder"`を使う方法もREADMEに記載されています。

手順と機能は公式READMEに基づきます。実機での動作確認および再現性は未確認です。

## 変更履歴

- 2026-12-31: 初回登録
