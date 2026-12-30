---
name: "闲鱼超级管家"
genre: "other"
url: "https://github.com/Mxucc/xianyu-super-butler"
repo: "Mxucc/xianyu-super-butler"
license: "unknown"
stars: 2481
language: "Python"
created: "2026-03-01"
updated: "2026-07-24"
forks: 409
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 6936
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: READMEはMIT Licenseへのリンクを示す一方、同じREADMEの免責文で商用利用を禁止しており、適用される利用条件が食い違っている。 READMEはMIT Licenseへのリンクを掲載する一方、「严禁用于商业用途」（商用利用を厳禁）と記載しています。適用されるライセンス条件は確定できません。README記載の機能・成功率・性能改善は作者の説明であり、独立確認されていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/bkdgiffug/status/2125853058424778935"]
fetched_at: "2026-12-30T15:20:26.789143+00:00"
---

# 闲鱼超级管家

## 出来ること

- READMEは、キーワード・商品別・デフォルトの自動返信、AIによる価格交渉、複数規格の商品への自動発送、遅延発送、カード券管理、注文一覧・更新、複数アカウント管理、統計、Excel入出力などを機能として挙げています。スライダー認証の成功率99%という記載もありますが、測定条件や独立した検証は示されていません。

## 目的・背景

- READMEによると、zhinianboke/xianyu-auto-replyを基に二次開発した、閑魚店舗向けの自動返信・管理プラットフォームです。

## 依存関係

- README記載の技術スタックは、バックエンドがFastAPI、Python 3.11以降、SQLite、Playwright、WebSocket、Asyncio、フロントエンドがReact 18、TypeScript、Vite、Tailwind CSS、Framer Motion、Zustandです。依存パッケージの個別バージョンや必要な外部サービスは、提示されたREADME本文からは確認できません。

## 実行条件

- READMEの手順はPython 3.11以降とpnpmを使い、requirements.txtのインストール、frontendでのpnpm installとpnpm run buildの後、プロジェクトルートでpython Start.pyを実行する構成です。作者の説明ではバックエンドが8080番ポートで起動し、フロントエンドの静的ファイルも配信します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：リポジトリをcloneし、プロジェクトルートでpip install -r requirements.txtを実行。frontendディレクトリでpnpm install、pnpm run buildを実行した後、ルートに戻ってpython Start.pyを実行します。初回は画面の案内に従って管理者アカウントを登録し、閑魚アカウントを追加して返信ルールを設定する、と説明されています。

## 変更履歴

- 2026-12-30: 初回登録
