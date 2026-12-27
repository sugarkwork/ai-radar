---
name: "Weekend City Trip · 城市周末玩法 Skill 合集"
genre: "coding-agent"
url: "https://github.com/liangdabiao/weekend-city-trip"
repo: "liangdabiao/weekend-city-trip"
license: "unknown"
stars: 104
language: "HTML"
created: "2026-06-29"
updated: "2026-12-26"
forks: 11
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 407
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載内容を紹介しており、各機能の実用性・再現性は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/fhwofjow51260/status/2136836934219817295"]
fetched_at: "2026-12-27T06:29:06.715003+00:00"
---

# Weekend City Trip · 城市周末玩法 Skill 合集

## 出来ること

- READMEによると、2つのAI Skillを収録。`weekend-city-trip`は11分野の検索結果をまとめた10節のMarkdown攻略を作成し、オプションでHTMLレポートや高徳地図パネルも生成する。`weekend-newplay-map`は通常の観光地を除外して新しいイベントを探し、日別ルート表とTencent Maps GL JSの単一HTML地図を作る。いずれも中国大陸の都市向けと記載。

## 目的・背景

- 週末旅行の行き先調査を、AI Skillで検索・整理して実行可能なルートや地図にまとめるためのリポジトリ。全般的な都市調査用と、新規・期間限定イベント探索用の2種類を提供する。

## 依存関係

- README記載では、検索にAnysearch WebSearch APIまたはTencent Yuanbao Search WSAを利用。`weekend-city-trip`の地図生成には高徳のWebサービスKey、JavaScript API Key、安全密钥が必要。`weekend-newplay-map`はTencent WSAのAPI Keyが必須。Python 3.7+（前者）、Python 3（後者）が記載され、後者のNode.jsは構文検証時のみ。

## 実行条件

- Claude Code、Codex、WorkBuddyなど、Skillディレクトリに対応するAIコーディングアシスタント向け。READMEの案内では、Skillディレクトリを対応する`.claude/skills/`または`.workbuddy/skills/`等に配置して利用する。対象地域は中国大陸の都市。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、使いたい`skills/weekend-city-trip/`または`skills/weekend-newplay-map/`を対応エージェントのSkillディレクトリへコピーする。必要なAPI Keyをプロジェクトルートの`.env`または環境変数に設定し、エージェントに都市・日程・希望条件を伝える。新活動SkillはREADME記載の例として、付属`wsa_search.py`をPythonで実行して検索結果を出力する方法もある。

## 変更履歴

- 2026-12-27: 初回登録
