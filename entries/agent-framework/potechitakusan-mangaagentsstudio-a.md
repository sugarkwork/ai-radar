---
name: "MangaAgentsStudio-A（漫画制作キット）"
genre: "agent-framework"
url: "https://github.com/potechitakusan/MangaAgentsStudio-A"
repo: "potechitakusan/MangaAgentsStudio-A"
license: "MIT"
stars: 130
language: "Python"
created: "2026-09-13"
updated: "2026-12-22"
forks: 15
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 21
size_kb: 86484
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/tetumemo/status/2124137047426568557"]
fetched_at: "2026-12-26T13:56:11.261743+00:00"
---

# MangaAgentsStudio-A（漫画制作キット）

## 出来ること

- 漫画の企画・字コンテ・ネーム、コマ割り設計、作品やページのレビュー、画像生成手段を使った作画、フキダシ・縦書き文字の組版、PNGプレビューを支援します。希望時にはレイヤー分けPSDの作成・検証にも対応するとREADMEに記載されています。動画での演出試作は任意機能です。

## 目的・背景

- 単体で起動する漫画作成アプリではなく、CodexなどのAIエージェントと画像生成手段を組み合わせる制作キットです。作品ごとのプロジェクトをキット外に作り、その作品フォルダでエージェントを開いて制作する構成です。

## 依存関係

- 制作を進めるAIエージェントを1つ選び、作画手段も1つ用意します。作画手段の例はCodex内蔵画像生成、NovelAI API、PixAI API、外部生成環境です。組版やPNGビルドにはPython 3.10以上とPillowが必要です。PSD出力・再読込検証にはPython 3.12以上とPillow、numpy、psd-toolsが必要とREADMEに記載されています。

## 実行条件

- 作品プロジェクト作成はWindowsでPowerShell 5.1以上、LinuxでBashとPython 3.10以上。Macは公式アプリ手順の参照情報のみで実機未検証とREADMEに記載されています。組版・PNGビルドはPython 3.10以上とPillowを使用します。作画サービスや画像生成環境の利用条件は選択した手段に依存します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、GitHubからZIPを取得して展開するかgit cloneし、キットのフォルダをCodexで開いて作品プロジェクトの作成を依頼します。作成された作品フォルダを開き直して新しい会話を始め、キャラクター・あらすじ・ページ数などを伝えて制作を進めます。

## 変更履歴

- 2026-12-26: 初回登録
