---
name: "Ref-to-PPTX"
genre: "coding-agent"
url: "https://github.com/forguse/ref-to-pptx-skill"
repo: "forguse/ref-to-pptx-skill"
stars: 1083
forks: 129
open_issues: 1
size_kb: 23131
language: "Python"
created: "2026-11-28"
updated: "2026-12-14"
archived: false
license: "MIT"
commits_30d: 12
commits_90d: 12
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2132800475435012312"]
fetched_at: "2026-12-26T11:15:09.394386+00:00"
---

# Ref-to-PPTX

## 出来ること

- 視覚参考と内容資料をもとにページを設計し、HTMLプレビューを作成してから編集可能なPPTXを書き出す。READMEにはHTMLのページ別スクリーンショット確認、PPTX書き出し後の見た目の照合、検証記録を残す手順も記載されている。作者が案内する機能と手順の掲載であり、独立した実機検証は未実施。

## 目的・背景

- CodexなどのAgent Skills対応クライアントで、アップロードした参考稿や内容資料を使ってプレゼンテーションを作成するためのSkill。READMEでは、参考稿を先にアップロードし、HTMLプレビューを確認してから編集可能なPPTXを作る流れを案内している。

## 依存関係

- README記載のセットアップではPython 3.12以上、Node.js 20以上（npmを含む）が必要。HTMLプレビューの描画には起動可能なEdgeまたはChrome、もしくはPlaywright Chromiumを利用し、利用可能なブラウザーがない場合はセットアップスクリプトがChromiumを導入する。PPTX書き出しにはPPT Master 6.9.0以上を使用する。依存関係の追加取得にはネット接続が必要。

## 実行条件

- READMEでは、Skillディレクトリで `python scripts/setup.py` を実行してセットアップし、`python scripts/setup.py --check` で依存関係を自検する手順を記載。WindowsではPython Launcherの `py -3`、macOS/Linuxで `python3` のみ利用可能な場合は `python3` を使う。HTML生成、描画確認、PPTX書き出しにはNode.jsと利用可能なブラウザー環境も必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの案内に従ってSkillディレクトリをCodexのユーザー用 `~/.agents/skills/` またはプロジェクト用 `.agents/skills/` に置く。2. Python 3.12以上とNode.js 20以上を用意し、`python scripts/setup.py` を実行する。3. 参考PDF、PPTXまたはスクリーンショットと内容資料を対話に添付し、SkillにHTMLプレビューを作らせる。4. `python scripts/build_html.py --spec work/authoring/deck.json --out work/my-deck` と `node scripts/render_check.cjs --out work/my-deck` でプレビューを生成・確認する。5. 各ページのHTML画像を確認し、観察記録を登録してから `python scripts/export_pptx.py --out work/my-deck --pptx work/my-deck/slides.pptx` を実行する。6. 書き出したPPTXをHTMLプレビューと照合する。コマンド例と前提条件は公式READMEの記載に基づく。

## 変更履歴

- 2026-12-26: 初回登録
