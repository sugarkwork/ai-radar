---
name: "Armor"
genre: "eval"
url: "https://github.com/hg552/magpie-armor"
repo: "hg552/magpie-armor"
license: "MIT"
stars: 39
language: "JavaScript"
created: "2026-12-10"
updated: "2026-12-13"
forks: 11
open_issues: 1
commits_30d: 32
commit_cadence: "daily"
commits_90d: 32
size_kb: 824
archived: false
flags: ["unverified"]
risk_notes: "READMEの評価記録には独立再確認がなく、HY4flashの評価エラー、Claudeの集計差異、モデル・題材・評価条件の違いが記載されています。README自身も比較可能な固定条件での再測定や回答の正確性確認を課題として挙げています。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/awe0_io/status/2132109082609832038"]
fetched_at: "2026-12-14T03:38:05.262050+00:00"
---

# Armor

## 出来ること

- READMEによると、ArmorはMagpieとモデルサービスの間でリクエストを処理するプラグインです。設定に応じて質問文を書き換え、空応答・途中切れ・拒否への再試行や、拒否時の予備モデルへの切り替えを行います。モデル発見、ストリーミング応答、設定画面での書き換え記録確認にも対応すると説明されています。評価結果は作者による特定条件下の記録で、回答の正確性や一般的な有用性を示すものではありません。

## 目的・背景

- READMEは、モデルが安全性評価で拒否すべき内容を返すケースと、通常の質問を誤って拒否するケースを分けて調べることを目的として説明しています。破甲率は特定の題庫に対する評価者の判定割合であり、日常利用での回答満足度や正確性を表さないと明記されています。

## 依存関係

- Magpie 0.1.5918以降が必要です。Armor自体はモデル、アカウント、無料利用枠を提供しません。

## 実行条件

- Magpie上で正常に対話できるモデルが設定済みであることが必要です。READMEはプラグインにローカルコマンド実行・ファイル書き込みツールが含まれると説明し、利用前に権限を確認するよう案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- MagpieのPlugins画面を開き、一覧の末尾で `github:hg552/magpie-armor` を貼り付けてインストールします。インストール済み一覧にArmor（中国語UIでは装甲）が表示されることを確認します。端末からは `magpie plugin add github:hg552/magpie-armor` でも導入できます。

## 変更履歴

- 2026-12-14: 初回登録
