---
name: "pi-commandcode-provider"
genre: "coding-agent"
url: "https://github.com/patlux/pi-commandcode-provider"
repo: "patlux/pi-commandcode-provider"
license: "MIT"
stars: 223
language: "TypeScript"
created: "2026-05-05"
updated: "2026-12-28"
forks: 75
open_issues: 0
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 100
size_kb: 1828
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「18モデル」という数は、提示されたREADME本文では確認できない。モデル一覧は変動するとREADMEに記載されている。利用にはCommand Codeアカウント、APIキー、およびProvider APIアクセス権のあるプランが必要で、料金の具体額は提示READMEにない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2130558279302496634"]
fetched_at: "2026-12-28T21:27:32.366714+00:00"
---

# pi-commandcode-provider

## 出来ること

- PiとOh My PiからCommand Code Provider APIを利用し、モデル一覧の取得とモデル選択、チャット推論を行う。モデルのカタログ情報に応じてClaudeはAnthropic Messages、Responses対応モデルはResponses、それ以外はChat Completionsの経路を選択する。モデルごとの接続先を上書きし、状態・診断コマンドで有効な経路を確認できる。

## 目的・背景

- READMEでは、Command CodeのProvider APIへ接続する非公式コミュニティ製プロバイダーとして説明されている。推論にはProvider APIアクセス権が必要で、GoプランにはAPIアクセスが含まれないと記載されている。モデルカタログの掲載は個別アカウントでの利用可否を示すものではない。

## 依存関係

- PiまたはOh My Piのホスト環境と、Command Codeアカウント、APIキー、およびProvider APIアクセス権のあるプランが必要。READMEはPiへのnpmパッケージ導入とOh My Piのプラグイン導入手順を示している。提示されたREADME範囲では、ホストの対応バージョンや追加依存パッケージの要件は確認できない。

## 実行条件

- Command Codeの利用条件・提供状況・料金が適用される。認証情報はホストの認証ファイル、環境変数、またはログイン操作で設定できる。推論APIの権限がない場合は403エラーで停止し、内部のalpha/generate経路へ自動再試行しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Piでは `pi install npm:pi-commandcode-provider` を実行し、Piを起動または再読み込みする。`/login` で「Use a subscription」から「Command Code」を選び、ブラウザログインまたはAPIキーを設定する。`/model` でモデルを選択する。Oh My Piでは `omp plugin install pi-commandcode-provider` の後、再起動または `/reload` を行い、同様にログインしてモデルを選ぶ。

## 変更履歴

- 2026-12-28: 初回登録
