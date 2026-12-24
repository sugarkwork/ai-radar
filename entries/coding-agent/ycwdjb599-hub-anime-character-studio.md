---
name: "Anime Character Studio"
genre: "coding-agent"
url: "https://github.com/ycwdjb599-hub/anime-character-studio"
repo: "ycwdjb599-hub/anime-character-studio"
license: "unknown"
stars: 324
language: "Python"
created: "2026-12-17"
updated: "2026-12-21"
forks: 24
open_issues: 2
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 3738
archived: false
flags: ["unverified"]
risk_notes: "GitHub API上のリポジトリライセンスは不明です。READMEではSkill内の説明・プロンプト・スクリプト・起稿用パラメータをMITとしていますが、デモ画像・動画・モデル・衣装・docs/media/・第三者素材は対象外とされています。各素材の個別利用条件はREADMEから確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/0xCheshire/status/2134904008498422236"]
fetched_at: "2026-12-24T09:17:23.303384+00:00"
---

# Anime Character Studio

## 出来ること

- Codex向けSkillで、参照画像や動画を手がかりに編集可能なBlenderキャラクターを作る手順を案内します。READMEは、正面・斜め・側面の確認、連続回転での形状確認、身体・衣装・リグの作業、視点ごとの修正と未完了項目の記録を説明しています。

## 目的・背景

- キャラクターの見た目を複数の角度で確認しながらBlender上で調整するためのワークフローです。README掲載の阿笺は作者が複数回のモデリング、手動選定、精修を行った開発例とされています。

## 依存関係

- Blenderが必要です。READMEによると、任意のローカルツールはPython 3.10以上、FFmpeg、ffprobeを使用し、Blender 5.1.2でテストされています。

## 実行条件

- SkillをCodexに導入して利用します。READMEは中国語・英語・日本語・韓国語での利用を案内しています。キャラクター画像などの素材は利用者が用意する必要があり、READMEでは阿笺の工程、衣装、元動画は配布物に含まれないとしています。

対応言語: READMEは中国語、英語、日本語、韓国語での利用を案内しています。（出典: https://github.com/ycwdjb599-hub/anime-character-studio）
日本語対応: READMEは日本語での指示利用を明記しています。対応範囲は同READMEの案内に基づきます。（出典: https://github.com/ycwdjb599-hub/anime-character-studio）

## 最短手順

- READMEの案内では、Skillをインストールして新しい対話を開始し、利用権のあるキャラクター画像を添付して作業を依頼します。先に顔を作る場合は正面・両側の斜め顔・側面と連続回転を確認し、確認後に身体、衣装、リグへ進めます。手動導入ではZIP内の `skills/anime-character-studio` をプロジェクトの `.agents/skills/` に配置します。

## 変更履歴

- 2026-12-24: 初回登録
