---
name: "CAD Skill for Claude Code"
genre: "coding-agent"
url: "https://github.com/flowful-ai/cad-skill"
repo: "flowful-ai/cad-skill"
license: "unknown"
stars: 816
language: "Python"
created: "2026-02-10"
updated: "2026-11-09"
forks: 59
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 2736
archived: false
flags: ["unverified"]
risk_notes: "STL生成やプレビュー、反復修正の動作はREADMEの説明に基づき、独立した実機検証は未確認。README記載のPython条件は3.10〜3.12。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/51mplicity/status/2124212578746352062"]
fetched_at: "2026-12-26T20:19:06.132180+00:00"
---

# CAD Skill for Claude Code

## 出来ること

- READMEによると、Claude Codeで物体の要件を伝えるとCadQuery用のパラメトリックなスクリプトを作成し、STLを書き出してプレビューをレンダリングしながら修正を進めるためのスキル。Gridfinity用スクリプト、組み合わせ部品の適合確認、3Dスキャンからポケット輪郭を抽出するスクリプト、STLプレビューやSTLから3MFへの変換ツールも含む。これらの機能説明はREADMEの記載であり、独立検証は未確認。

## 目的・背景

- 物理物体の説明から、パラメトリックな3Dプリント用モデル作成をClaude Code上で支援するためのリポジトリ。READMEにはMakerWorld掲載例や、写真・寸法をもとにした部品設計例も紹介されている。

## 依存関係

- README記載の必要条件はPython 3.10〜3.12とCadQuery。uvを使う導入例ではPython 3.12を取得し、requirements.txtから依存パッケージをインストールする。

## 実行条件

- Claude Codeのスキルとして ~/.claude/skills/parametric-3d-printing にcloneして導入する手順がREADMEにある。導入後は3Dプリント関連の依頼による自動起動、または /parametric-3d-printing の明示呼び出しで利用する説明。動作確認は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順例：`mkdir -p ~/.claude/skills` の後、`git clone https://github.com/flowful-ai/cad-skill ~/.claude/skills/parametric-3d-printing`。依存関係はPython 3.10〜3.12環境で `pip install -r requirements.txt`、またはuvを使う方法が掲載されている。

## 変更履歴

- 2026-12-26: 初回登録
