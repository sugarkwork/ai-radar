---
name: "漫剧老李"
genre: "video-gen"
url: "https://github.com/lixiaoxiao9888-create/manju-laoli-skill"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。対応プラットフォームや品質管理の機能はREADMEの説明に基づく。"
repo: "lixiaoxiao9888-create/manju-laoli-skill"
stars: 4008
forks: 503
open_issues: 15
size_kb: 4729
language: "Python"
created: "2026-08-15"
updated: "2026-12-14"
archived: false
license: "MIT"
commits_30d: 10
commits_90d: 42
commit_cadence: "weekly"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/Chenfacai0/status/2134645997418725831"]
fetched_at: "2026-12-20T23:43:35.792658+00:00"
---

# 漫剧老李

## 出来ること

- READMEによると、脚本、キャラクター・場面・小道具の設定、絵コンテ、Seedance向けの構造化プロンプト、素材接続表を作成する。出力にはオフラインHTML看板も含まれる。画像や完成動画は外部で生成する必要がある。

## 目的・背景

- 短編ドラマや漫劇の制作工程を整理し、ショット間の設定の一貫性を管理するためのエージェント用ルール集。V8.2.0-SLIMは総合制御1個と子スキル10個で構成される。

## 依存関係

- READMEはOpenClaw、WorkBuddy、Coze、Difyなどを対応環境として挙げる。動画モデルはSeedance 2.5または2.0を指定する。自動チェックの例にはPython 3を使用する。

## 実行条件

- 複数スキル対応環境では総合制御と子スキルの11ディレクトリを同じ階層に配置する。単一スキル環境ではshort-drama-director/SKILL.mdを入口として子スキルを同階層に置く。MITライセンス。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリのルートで `openclaw skills install ./short-drama-director --as short-drama-director` を実行する。2. `python3 short-drama-director/scripts/check_package.py` でパッケージを検査する。3. 制作時に素材の由来、モデル、画幅、納品形式、必要に応じて段間の接続方法と画風を選択する。

## 変更履歴

- 2026-12-20: 初回登録
