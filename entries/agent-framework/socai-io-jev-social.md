---
name: "Jev Social"
genre: "agent-framework"
url: "https://github.com/socai-io/jev-social"
repo: "socai-io/jev-social"
license: "MIT"
stars: 254
language: "JavaScript"
created: "2026-09-18"
updated: "2026-12-22"
forks: 45
open_issues: 13
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 43
size_kb: 7930
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2132105960273408305"]
fetched_at: "2026-12-27T02:33:42.753373+00:00"
---

# Jev Social

## 出来ること

- READMEによると、JevがInstagram、TikTok、LinkedInの調査で次の操作を選び、ローカルのsocai CLIがログイン済みChrome上で実行します。検索、対象プロフィールや投稿を開く、コメントを読むなどの操作結果を次の判断に戻し、取得した情報から出典付きレポートを作成できます。TikTokのメディア取得は、調査目的で明示的に要求された場合に限り選択肢になります。これらはREADMEの説明であり、独立した実機検証結果ではありません。

## 目的・背景

- 変化するブラウザー状態から許可された操作候補を組み立て、Jevの選択、CLIによる実行、取得結果による次の候補の更新を分けて扱う構成です。READMEでは、任意のDOM座標やシェルコマンドをJevに生成させない設計と説明しています。

## 依存関係

- Node.js 22以上、Chrome、socai CLIが必要です。既定の判断プロバイダーはOpenRouterで、オンボーディング時にOpenRouterキーを求めます。レポート生成は既存のOpenRouterキーを使い、既定モデルはopenai/gpt-4o-miniです。

## 実行条件

- ChromeでInstagram、TikTok、またはLinkedInにログイン済みであることがREADME記載の試用条件です。macOSとWindowsではオンボーディングが不足しているsocai CLIをインストールできます。Linuxではsocai CLIを先に用意してPATHに置くか、SOCAI_BINを設定します。非対話インストールには明示的な--installが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22以上とChromeを用意し、対象サービスにChromeでログインします。README記載のコマンドを実行します。

```bash
npx github:socai-io/jev-social#v0.1.13 onboard
npx github:socai-io/jev-social#v0.1.13
```

既定のOpenRouterプロバイダーを使う場合は、オンボーディングでOpenRouterキーを入力します。2つ目のコマンドでローカルのデモが開きます。

## 変更履歴

- 2026-12-27: 初回登録
