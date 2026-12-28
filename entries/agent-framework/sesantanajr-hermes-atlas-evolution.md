---
name: "Atlas Evolution"
genre: "agent-framework"
url: "https://github.com/sesantanajr/hermes-atlas-evolution"
repo: "sesantanajr/hermes-atlas-evolution"
license: "MIT"
stars: 35
language: "Python"
created: "2026-11-15"
updated: "2026-12-10"
forks: 2
open_issues: 1
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 100
size_kb: 28324
archived: false
flags: ["unverified"]
risk_notes: "README内で現行機能の説明とv0.14.3を対象にした説明が混在している。対象バージョンごとの機能差や、記載された効果の独立検証は未確認。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2130512820752031817"]
fetched_at: "2026-12-28T23:18:17.621095+00:00"
---

# Atlas Evolution

## 出来ること

- READMEによると、Hermes Agent向けプラグインとして、ツールエラーと同一ターン内の回復を記録して教訓を作成し、プロフィールごとのEvolution Index（0〜100）を表示する。複数プロフィールの状態、ゲートウェイのメモリ使用量、Hermes更新後のドリフト確認や、メモリ・スキル関連の管理機能も掲げている。これらはREADMEの機能説明であり、独立した実測結果ではない。

## 目的・背景

- 作者は、長期運用するHermes環境でプロフィール間に蓄積するツールエラー、重複・未使用のプラグインやスキル、メモリの重複、更新後の古い設定などを管理する目的を説明している。

## 依存関係

- READMEは依存関係をPython標準ライブラリのみと記載している。導入手順ではgitを要求している。

## 実行条件

- README記載の要件はHermes Agent 0.23.1以上（1.0.0以上まで最適化と記載）、Python 3.11〜3.14、git。プラグインはプロフィールごとに読み込まれる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順例：`hermes plugins install hermes-atlas-evolution`、続けて`hermes plugins enable hermes-atlas-evolution`。GitHubから直接導入する例は`hermes plugins install sesantanajr/hermes-atlas-evolution --enable`。全プロフィールへ導入する例として、リポジトリをcloneして`sh hermes-atlas-evolution/install.sh --all --install-missing`を実行する方法も記載されている。

## 変更履歴

- 2026-12-28: 初回登録
