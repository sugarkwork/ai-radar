---
name: "webctl"
genre: "agent-framework"
url: "https://github.com/dorkitude/webctl"
repo: "dorkitude/webctl"
license: "MIT"
stars: 169
language: "Go"
created: "2026-09-20"
updated: "2026-11-07"
forks: 18
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 1055
archived: false
flags: []
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2138991298380009787"]
fetched_at: "2027-01-02T07:17:03.923043+00:00"
---

# webctl

## 出来ること

- 検索プロバイダーの結果をJevで評価し、関連度の高い結果を選別して重複を整理するWeb検索CLI。`--scrape --filter-chunks`では上位ページを取得してテキストを分割し、クエリと目的に関連するチャンクを選別する。READMEはコンテキストに入る情報量を抑えられると説明しているが、削減量や品質の独立検証は確認できていない。

## 目的・背景

- 作者は自身のPi/Kimi K3チャット環境に、ClaudeやCodexにあるようなWeb検索機能を加える目的で作り、現在はClaude/Codexでも利用しているとREADMEに記載している。

## 依存関係

- Jevキーを設定するとキーを設定した検索プロバイダーを利用する。キーなしでも複数の検索エンドポイントやDuckDuckGoを利用できるとREADMEに記載されている。Brave Searchを使う場合はAPIキーが必要。導入方法としてHomebrew、apt、npm、`go install`が記載されている。

## 実行条件

- READMEにはmacOS/Linux向けamd64・arm64のリリースバイナリ、Homebrew（macOS/Linux）、apt（Debian/Ubuntu）、npm、Goからの導入方法が記載されている。キーなしの検索はIP単位の制限を受ける場合があり、READMEは1日数十回程度の検索後に制限され得ると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、対応する方法でインストールし、`webctl setup`でJevキーを設定してから、`webctl search "検索語" --goal "必要な情報"`を実行する。キーを設定しない場合も検索できるが、利用可能な検索結果が薄くなることがあるとREADMEに記載されている。

## 変更履歴

- 2027-01-02: 初回登録
