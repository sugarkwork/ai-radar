---
name: "Skilluminati"
genre: "eval"
url: "https://github.com/yxssxn/skilluminati"
repo: "yxssxn/skilluminati"
stars: 2
forks: 2
open_issues: 0
size_kb: 2367
language: "Python"
created: "2026-11-11"
updated: "2026-12-09"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 7
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2130875176963199444"]
fetched_at: "2026-12-28T06:19:10.142434+00:00"
---

# Skilluminati

## 出来ること

- Hermesで使ったスキルについて、同じタスクへの回答をスキルあり・なしで作成し、Owlが回答の順序を入れ替えて盲検比較します。Better / Same / Worseの件数などから、Enlightened、Dead weight、Hindrance、Unprovenの判定を表示します。タスクごとの回答、件数、判定時のチェックも確認できます。

## 目的・背景

- スキルを追加するとプロンプトに指示が増えるため、そのスキルが回答を改善しているかを調べるツールです。READMEは、評価結果が真実を確定するものではなく、ツールを使う仕事やセッション全体での効果、別モデルでの効果は十分に判定できないと説明しています。作者環境の集計値もREADMEにありますが、作者自身の履歴とモデルによる報告です。

## 依存関係

- READMEの導入手順ではHermesのプラグイン機能を使います。Hermes DesktopでサイドバーのSkilluminatiページを使う場合は、Capabilities -> Plugins -> Skilluminatiを有効にします。

## 実行条件

- 新規インストールでは履歴がないため、README記載の組み込み質問を使って評価を開始できます。履歴からはスキルの直近12回の利用を使い、利用可能な履歴が6回未満の場合は、組み込み質問セットがあるスキルに限りフォールバックします。回答生成と判定には設定中のモデルを使います。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のコマンドで導入・有効化します。

```bash
hermes plugins install yxssxn/skilluminati/plugin
hermes plugins enable skilluminati
```

Hermes DesktopでSkilluminatiページを使う場合は、Capabilities -> Plugins -> Skilluminatiも有効にします。新しいチャットで `/skilluminati systematic-debugging` を実行すると評価が始まります。進行中の評価は `/skilluminati stop` で停止できます。

## 変更履歴

- 2026-12-28: 初回登録
