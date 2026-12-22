---
name: "CAD Studio"
genre: "3d-motion"
url: "https://github.com/filippofinke/cad-studio"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。生成結果や所要時間は作者の説明に基づく。"
repo: "filippofinke/cad-studio"
stars: 49
forks: 5
open_issues: 1
size_kb: 39352
language: "Swift"
created: "2026-10-06"
updated: "2026-10-10"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 13
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/hsianghui/status/2134487000661348633"]
fetched_at: "2026-12-21T10:59:16.176485+00:00"
---

# CAD Studio

## 出来ること

- READMEによると、自然言語の指示からパラメトリックなmodel.pyを生成し、STEP、STL、3MF、PDF図面を出力する。3D表示、断面表示、距離測定、寸法スライダー、版の比較、機構の動作シミュレーションを備える。

## 目的・背景

- Claude CodeまたはCodex CLIがbuild123dのスクリプトを作成・修正し、CAD Studioが生成ファイルを監視して表示を更新する。印刷用の部品配置や版管理も行うと作者は説明している。

## 依存関係

- Claude CodeまたはCodex CLIのログインが必要。uvまたはPython 3.10–3.13を使用し、初回起動時にbuild123dを導入する。専用Python環境にはmatplotlibとnumpyも含まれる。

## 実行条件

- macOS 15以降。ソースビルドにはXcode 16以降が必要。生成には利用するエージェントの契約枠を使用する。配布アプリは未公証とREADMEに記載されている。MITライセンス。ファイル内の寸法単位は常にmm。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ReleasesからCADStudio.dmgを取得し、アプリをApplicationsへ移す。
2. Claude CodeかCodex CLIにログインし、Settings → Agentで選択する。
3. 初回起動時にプリンターと表示単位を選ぶ。
4. プロジェクトを作成して部品の要件を入力する。
5. 3D表示と図面を確認し、必要に応じて寸法変更や再生成を行う。

## 変更履歴

- 2026-12-22: 初回登録
