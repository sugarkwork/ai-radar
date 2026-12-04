---
name: "minigame-skills"
genre: "coding-agent"
url: "https://github.com/threeaus/minigame-skills"
repo: "threeaus/minigame-skills"
license: "unknown"
stars: 25
language: "unknown"
created: "2026-11-28"
updated: "2026-11-28"
forks: 6
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 18
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは取得済み情報でunknown。READMEにもライセンスの記載がなく、利用・再配布条件は確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/threeaus/status/2126595779238527372"]
fetched_at: "2026-11-29T03:33:26.166597+00:00"
---

# minigame-skills

## 出来ること

- READMEによると、`minigame-make`は8段階の制作フローを進め、前段階の抜けを知らせる。`minigame-qa`は同じフローに沿って項目を確認し、証拠を取り直して修正リストを作る。進捗は対象ゲームプロジェクトのルートにある`GAME_PIPELINE.md`に記録する。

## 目的・背景

- 小游戏制作の工程とQAをClaude Codeのskillとしてまとめたリポジトリ。READMEは、各段階に通過条件を設け、工程の漏れを知らせる仕組みを説明している。

## 依存関係

- READMEでは、音效制作にElevenLabsのAPIキー（環境変数`ELEVENLABS_API_KEY`）が必要で、音楽制作にはSunoアカウントが必要とされている。`sakurai`と`gamedev-prompt-workflow`は任意で、未導入でもskill内の説明で利用できるとしている。

## 実行条件

- README記載の対象はClaude Code。skillを`~/.claude/skills/`へ配置して使う。Sunoを使う場合は利用者自身のブラウザーでログインする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、リポジトリをcloneし、`minigame-make`と`minigame-qa`のディレクトリを`~/.claude/skills/`へコピーすること。その後Claude Codeで`/minigame-make`または`/minigame-qa`を実行するか、小游戏制作やQAを依頼する。

## 変更履歴

- 2026-12-04: 初回登録
