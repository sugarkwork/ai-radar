---
name: "Hermes Jev Skills"
genre: "agent-framework"
url: "https://github.com/kerpopule/hermes-jev-skills"
repo: "kerpopule/hermes-jev-skills"
license: "MIT"
stars: 1400
language: "Python"
created: "2026-09-18"
updated: "2026-11-29"
forks: 133
open_issues: 15
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 4281
archived: false
flags: ["unverified"]
risk_notes: "速度・費用・評価結果は作者の報告。投稿の約0.4秒は全処理共通ではなく、READMEでは検索やスキル選択に別の所要時間が示されている。Jevの料金体系と利用上限は添付READMEからは不明。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2135001087799341423"]
fetched_at: "2026-12-21T14:39:58.077811+00:00"
---

# Hermes Jev Skills

## 出来ること

- モデルの振り分け、検索結果の順位付け、メモリの選別、スキル選択、メール分類、GUI操作候補の選択など。作者によればJevは文章を生成せず、選択やスコア付けを担当する。

## 目的・背景

- エージェントの小さな判断に高価なモデルを使う機会を減らす。READMEではモデル振り分けを約0.4秒、377スキルの選択を約2.8秒と報告している。検索は5回のライブ実行で中央値約1.9秒。

## 依存関係

- READMEではPython 3.9以上、追加依存なしと説明。Jev利用にはTypeSafeのAPIキーを設定する。

## 実行条件

- インストーラーはHermes、Claude Code、Codexを検出して導入する。Hermesではshadowモードで判断を記録できる。モデル切替は明示的に有効化する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを取得し、`python3 ~/hermes-jev-skills/install.py --check` で変更予定を確認する。
2. `python3 ~/hermes-jev-skills/install.py` を実行する。
3. `jev setup-key` でローカルの設定ページにキーを入力し、`jev doctor` を実行する。
4. Hermesでは `/jev routing shadow` で判断ログを確認する。

## 変更履歴

- 2026-12-22: 初回登録
