---
name: "Cinematic Director Skill"
genre: "prompt-design"
url: "https://github.com/wuwangzhang1216/DirectorSKILL"
repo: "wuwangzhang1216/DirectorSKILL"
license: "MIT"
stars: 447
language: "unknown"
created: "2026-05-25"
updated: "2026-08-31"
forks: 69
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 659
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/0xclayo/status/2119761986682536272"]
fetched_at: "2026-11-30T11:44:35.507238+00:00"
---

# Cinematic Director Skill

## 出来ること

- READMEによると、このClaude Code／Claude Agent向けスキルは、脚本、散文、または単一のキーフレームから、ビート、演出ノート、ブロッキング、カバレッジ付きショットリスト、キーフレーム用プロンプト、画像から動画への動きのプロンプト、音響計画、編集タイムライン、連続性資料、コード化された品質確認・修正手順を含む制作計画を作成する。20種類の監督スタイルを任意で全体に適用できると説明されている。

## 目的・背景

- READMEは、一般的な「cinematic」「dramatic」などの形容語中心のプロンプトでは、カメラ位置、人物の動き、動作の終点、ショット間で維持する要素が明確にならず、映像がスライドショーのようになる問題を挙げる。このスキルは、ショットの物語上の役割、ブロッキング、キーフレーム、連続性、失敗原因の診断を明示して制作計画を組み立てる方針として紹介されている。効果の独立した実測値はREADMEに示されていない。

## 依存関係

- READMEに記載されたインストール手順はGitHubリポジトリをユーザー単位の `~/.claude/skills/cinematic-director/` またはプロジェクト単位の `.claude/skills/cinematic-director/` にcloneするもの。外部生成サービスやモデルの依存条件は、提示されたREADMEの範囲では確認できない。

## 実行条件

- READMEではClaude CodeまたはClaude Agent向けのスキルとして説明され、インストール後にClaude Code（またはホストエージェント）を再読み込みすると利用可能になるとしている。機能ごとの対応自然言語や日本語での利用可否は、提示されたREADMEの範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順では、リポジトリを `~/.claude/skills/cinematic-director`（ユーザー単位）または `.claude/skills/cinematic-director`（プロジェクト単位）へcloneし、Claude Codeまたはホストエージェントを再読み込みする。更新時はインストール先で `git pull` を実行し、`SKILL.md` の `metadata.version` を確認する。READMEは、2.0.0で出力モードとパイプライン手順が変更され、旧版では新しいモードが利用できないように見える場合があると説明している。

## 変更履歴

- 2026-12-04: 初回登録
