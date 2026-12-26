---
name: "Dream House"
genre: "3d-motion"
url: "https://github.com/ranahaani/dream-house"
repo: "ranahaani/dream-house"
license: "unknown"
stars: 21
language: "Python"
created: "2026-12-10"
updated: "2026-12-14"
forks: 1
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 26422
archived: false
flags: ["unverified"]
risk_notes: "READMEは初版で、額縁や家具の選択には人の確認が必要と説明している。テストスイートはロードマップ上で未実装。README記載の動作例は作者による説明で、独立した実機検証ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2133049479586795853"]
fetched_at: "2026-12-26T04:56:49.176180+00:00"
---

# Dream House

## 出来ること

- 住宅のスケッチまたは部屋リストを入力し、Blenderで部屋・壁・ドア・窓・家具などを個別オブジェクトとして構築する。部屋ごとの静止画とドールハウス表示をレンダリングする。スケッチの読み取りを重ね描きで確認し、部屋の重なり、進入経路のない部屋、壁を貫通する家具、開閉を妨げるドアスイングを検査するとREADMEは説明している。

## 目的・背景

- 住宅スケッチや部屋の一覧から、家具を配置したBlender住宅モデルを作るClaude Skill。READMEによると、スケッチがない場合は部屋配置も自動で行う。READMEは初版であり、一部の構図や家具の選択には人の確認が必要としている。

## 依存関係

- README記載のセットアップではPython依存としてnumpyとpillowをインストールし、初回にPoly Haven由来のモデル・テクスチャを取得する。テクスチャ生成スクリプトも用意されている。

## 実行条件

- Blender 4.2以上、Python 3.10以上。READMEではmacOS上のBlender 5.3でテストしたと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/ranahaani/dream-house ~/.claude/skills/dream-house`、`cd ~/.claude/skills/dream-house`、`pip install numpy pillow`、`python3 engine/fetch_assets.py`、`python3 engine/gen_textures.py`。続いてClaudeに「Make my house in 3D」と依頼してスケッチを添付するか、部屋を文章で説明する。サンプルを直接実行する場合はREADMEの`spec_to_plan.py`、`validate_plan.py`、`draw_plan.py`、Blenderの`engine/build.py`の順に実行する。

## 変更履歴

- 2026-12-26: 初回登録
