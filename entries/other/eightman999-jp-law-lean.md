---
name: "jp-law-lean"
genre: "other"
url: "https://github.com/eightman999/jp-law-lean"
repo: "eightman999/jp-law-lean"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は9,582本を「日本の現行法令ぜんぶ」と説明するが、READMEでは9,582本に現行法令約9,000本のほか、廃止・失効分と未施行分が含まれるとしている。 投稿は9,582本を「日本の現行法令ぜんぶ」と説明しているが、公式READMEでは9,582本に廃止・失効分と未施行分も含むとしている。Leanが保証するのは抽出済み参照グラフの内部整合性で、抽出の忠実さや条文の意味内容は保証範囲外。全法令への適用件数などはREADME記載の作者報告。"
stars: 19
forks: 0
open_issues: 0
size_kb: 52412
language: "Lean"
created: "2026-12-08"
updated: "2026-12-10"
archived: false
license: "Apache-2.0"
commits_30d: 23
commits_90d: 23
commit_cadence: "daily"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/eightman999/status/2130694177315029363"]
fetched_at: "2026-12-28T09:45:54.391286+00:00"
---

# jp-law-lean

## 出来ること

- e-Gov法令API v2の法令JSONから条文参照を抽出し、参照先の条・項・号が符号化された構造内に存在するかをLean 4で検査するファイルを生成する。明示参照、範囲参照、相対参照、外部参照に対応する。法案の改正指示を検査する`lint`サブコマンドもREADMEに記載されている。

## 目的・背景

- 法令間・法令内の条文参照について、参照先構造との整合性を機械的に確認する。READMEでは、Lean 4のkernel検証が保証するのは抽出された参照グラフの内部整合性までと説明されている。抽出の忠実さや条文の意味内容は保証対象外。

## 依存関係

- README記載の生成処理はPython 3で実行し、生成したLeanファイルの検査にはLean 4 v4.33.1を使用する。リポジトリ直下から使うための薄いPython shimがあり、READMEでは依存インストールなしでの起動方法が示されている。

## 実行条件

- 法令JSONを用意してリポジトリ直下で実行する。生成したLeanファイルを検査するにはLean 4 v4.33.1を実行できる環境が必要。READMEには`elan run leanprover/lean4:v4.33.1 lean DenshiShomei.lean`の例がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 対象法令のJSONを用意する。
2. `python3 -m jp_law_lean generate --law data/law.json --out DenshiShomei.lean`を実行する。
3. `elan run leanprover/lean4:v4.33.1 lean DenshiShomei.lean`で生成ファイルを検査する。

## 変更履歴

- 2026-12-28: 初回登録
