---
name: "Scrapfly Anti-bot Detector"
genre: "other"
url: "https://github.com/scrapfly/Antibot-Detector"
repo: "scrapfly/Antibot-Detector"
license: "unknown"
stars: 690
language: "JavaScript"
created: "2025-09-03"
updated: "2026-11-17"
forks: 84
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 36
size_kb: 114268
archived: false
flags: ["unverified"]
risk_notes: "READMEは拡張が94技術を検出すると記載していますが、独立した検証結果は確認していません。Chrome以外のブラウザ対応、実用上の検出精度は不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/0xGky/status/2137766056357773688"]
fetched_at: "2027-01-01T04:00:02.043458+00:00"
---

# Scrapfly Anti-bot Detector

## 出来ること

- Chrome拡張として、閲覧中のページが使うアンチボットシステム、CAPTCHA、ブラウザフィンガープリンティング手法を検出し、検出候補ごとに信頼度・難易度・手掛かりを表示するとREADMEに記載されています。付属検出器は94技術（アンチボット49、CAPTCHA24、フィンガープリンティング21）。検出器はJSONファイルで、編集・追加・無効化できるとの説明です。これらの機能・検出数はREADMEの記載であり、独立した精度評価ではありません。

## 目的・背景

- Scrapflyは、スクレイピング時に対象ページを保護している仕組みを把握する用途と、自サイトのボット対策の外部確認、セキュリティ調査用途として開発したと説明しています。

## 依存関係

- READMEに実行時依存関係の一覧はありません。

## 実行条件

- READMEではChrome拡張としての導入を案内しています。Chrome Web Storeから入れる方法、またはGitHub ReleasesのZIPを展開して chrome://extensions でDeveloper modeを有効にし、Load unpackedから読み込む方法があります。ソースから使う場合はリポジトリをcloneしてそのまま読み込め、ビルド手順は不要と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub ReleasesからZIPを取得して展開し、Chromeで chrome://extensions を開いてDeveloper modeを有効化、Load unpackedを押して展開フォルダを選択します。ソース利用時はリポジトリをcloneし、同じ手順でclone先フォルダを読み込みます。

## 変更履歴

- 2027-01-01: 初回登録
