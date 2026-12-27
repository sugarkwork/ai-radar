---
name: "SkillNet"
genre: "agent-framework"
url: "https://github.com/zjunlp/SkillNet"
repo: "zjunlp/SkillNet"
license: "MIT"
stars: 1517
language: "Python"
created: "2026-01-10"
updated: "2026-12-19"
forks: 160
open_issues: 1
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 18
size_kb: 161594
archived: false
flags: ["unverified"]
risk_notes: "検索結果や品質評価の有効性はREADMEの説明に基づくもので、独立した動作検証はしていません。配布されたSkillの内容・依存関係・ライセンスは個別に確認してください。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ruyi3699/status/2131759478315905278"]
fetched_at: "2026-12-27T08:36:40.452104+00:00"
---

# SkillNet

## 出来ること

- 公開カタログからAgent Skillを検索・ダウンロードし、ローカルのSkillライブラリを分析して、タスクに合うSkillを候補としてルーティングするPython SDK／CLI。Skillの生成と品質評価、ローカルUIでの閲覧にも対応するとREADMEは説明しています。

## 目的・背景

- READMEでは、Skillをエージェントにタスクの実行方法を教えるフォルダー（SKILL.mdと任意のスクリプト・参照ファイル）として説明しています。公開カタログから探す方法と、自作Skillをローカルライブラリにまとめて再利用する方法を提供します。

## 依存関係

- CLI／SDKの実行にはPython 3.10以上が必要です。ローカルUIの例では `pip install "skillnet-ai[ui]"` を案内しています。

## 実行条件

- READMEのクイックスタートは `pip install skillnet-ai` の後に `skillnet search "code review" --limit 3` を実行します。READMEは公開カタログ検索にモデルAPIキーは不要としています。ローカルUIは `pip install "skillnet-ai[ui]"` の後に `skillnet ui` で起動する例があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.10以上の環境で `pip install skillnet-ai` を実行し、続けて `skillnet search "code review" --limit 3` を実行します。検索結果の説明、出典、表示された評価を確認し、ダウンロード前にSkillの指示・依存関係・ライセンスを確認するようREADMEは案内しています。

## 変更履歴

- 2026-12-27: 初回登録
