---
name: "Spine Animation AI"
genre: "coding-agent"
url: "https://github.com/GenielabsOpenSource/spine-animation-ai"
repo: "GenielabsOpenSource/spine-animation-ai"
license: "unknown"
flags: ["unverified"]
risk_notes: "Claude Projectsでの手順はREADMEの説明であり、実用性や再現性は未確認。ライセンス欄はGitHub取得値がunknownだが、READMEにはPolyForm NC 1.0バッジがあるため、LICENSE本文の条件はこの資料だけでは確認できない。 GitHub APIでライセンスを確認できていません。"
stars: 948
forks: 129
open_issues: 2
size_kb: 32689
language: "Python"
created: "2026-02-24"
updated: "2026-08-26"
archived: false
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2125567678152872165"]
fetched_at: "2026-12-28T20:59:14.994130+00:00"
---

# Spine Animation AI

## 出来ること

- READMEによると、Spine 2D用に画像からパーツ位置を推定し、ボーン階層とdraw orderを含むskeleton JSONを構築し、idle・walk・run・attack・wave・jumpのアニメーション生成を支援するClaude agent skill。Spine Web Playerを使ったHTML5プレビュー生成や既存スケルトンの調整にも対応すると説明されている。

## 目的・背景

- キャラクター素材からSpine 2Dアニメーションを作る際の、パーツ配置・リグ構築・調整などの作業を支援することを目的としている。機能や効果はREADMEの説明に基づく。

## 依存関係

- README記載のClaude Projects手順では、SKILL.mdをProject Knowledgeに追加して素材をアップロードする。手動パイプラインではPythonスクリプトを使用し、単一画像からパーツを分割する手順にはGemini APIキーとgoogle-generativeaiが必要。

## 実行条件

- READMEはClaude Projects手順を「追加ソフト不要」と説明している。手動パイプラインではPython 3で各スクリプトを実行し、生成したpreview.htmlはブラウザで開く手順。Geminiによる分割を行う場合はGEMINI_API_KEYが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Projectsでは、新規Projectを作成し、Project KnowledgeにSKILL.md全文を追加して保存し、キャラクター素材をアップロードして作成内容を指示する。手動手順は、必要ならsplit_character.pyで画像を分割し、position_parts.pyで配置推定、build_spine_json.pyでJSON構築、make_atlas.pyでatlas作成、generate_spine_player.pyでHTMLプレビュー生成の順。

## 変更履歴

- 2026-12-28: 初回登録
