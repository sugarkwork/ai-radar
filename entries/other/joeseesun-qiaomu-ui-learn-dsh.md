---
name: "乔木 UI 学习 · DeepSeek Harness"
genre: "other"
url: "https://github.com/joeseesun/qiaomu-ui-learn-dsh"
flags: ["unverified"]
risk_notes: "README では DeepSeek Harness 0.2.2-rc.3 の要件と、0.4.0-rc.1 対応を記載しています。対象環境ごとの互換範囲はリリース版に依存します。macOS での検証範囲は記載されていますが、他 OS は実機未確認です。"
repo: "joeseesun/qiaomu-ui-learn-dsh"
stars: 146
forks: 17
open_issues: 0
size_kb: 12042
language: "TypeScript"
created: "2026-10-27"
updated: "2026-12-26"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 21
commit_cadence: "weekly"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/shenxiankk/status/2125233476420993330"]
fetched_at: "2026-12-28T03:33:18.252552+00:00"
---

# 乔木 UI 学习 · DeepSeek Harness

## 出来ること

- DeepSeek Harness 上でデザイン参考を閲覧し、UI 用語やスタイルを学び、コメントを Markdown に保存できます。README によると、13,561 件のデザイン参考、184 カテゴリ、検索・お気に入り・閲覧履歴、UI 辞典、スタイル図鑑、審美クイズ、評価・タグ・コメント、Markdown エクスポート、Obsidian データのインポートに対応します。5 つの Harness ネイティブ快捷操作も含みます。

## 目的・背景

- 既存の Obsidian 版「乔木 UI 学习」の图库・词典・风格・测验などの画面を DeepSeek Harness に移植し、ホスト側のコンテナ、ファイル保存、快捷操作、Home 連携を置き換えるプロジェクトです。

## 依存関係

- DeepSeek Harness が必要です。乔木 Home との連携には `qiaomuHome` v1 サービス対応版が必要で、Home がなくても単独利用できます。

## 実行条件

- README のインストール要件は DeepSeek Harness 0.2.2-rc.3。GitHub Releases から `.tgz` と `SHA256SUMS` を取得し、摘要を照合して Harness のプラグイン管理からローカル bundle をインストールします。macOS App には CLI が同梱されます。README には macOS の画面・ウィンドウ幅での検証が記載され、他 OS は実機未確認とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Releases から `.tgz` と `SHA256SUMS` を取得し、チェックサムを照合します。
2. DeepSeek Harness のプラグイン管理からローカル bundle をインストールします。
3. Harness の案内に従って再読み込みし、サイドバーから「乔木 UI 学习」を開きます。

CLI を使う場合は `dsh plugin --profile YOUR_PROFILE add /absolute/path/qiaomu-ui-learn-dsh-0.1.6.tgz` を実行します。

## 変更履歴

- 2026-12-28: 初回登録
