---
name: "DesignFirst Pro"
genre: "coding-agent"
url: "https://github.com/AshuaiStudio/DesignFirst-Pro"
repo: "AshuaiStudio/DesignFirst-Pro"
license: "unknown"
stars: 50
language: "Python"
created: "2026-12-07"
updated: "2026-12-07"
forks: 12
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 3009
archived: false
flags: ["unverified"]
risk_notes: "README上の成図・納品効果は作者による説明であり、独立検証は未確認。LICENSEは非商業利用を定め、商用利用や再配布には作者の書面許可が必要と記載されている。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/CY160909/status/2130099313686565303"]
fetched_at: "2027-01-02T06:22:07.307075+00:00"
---

# DesignFirst Pro

## 出来ること

- READMEでは、AI Skillが建築空間の企画からCAD出図までを支援すると説明されている。顧客要望と建築底図をもとに、要件整理、面積配分、動線計画、意思決定確認を経て作図する構成。作者はDXF、ベクトルPDF、Word資料を出力でき、Windows版AutoCADがある場合はDWG出力にも対応すると記載している。

## 目的・背景

- READMEは、曖昧な顧客要望からの企画とCAD作図を一連の工程にまとめ、前期の設計説明と後段の作図が分断される課題への対応を目的として掲げている。成図例や納品効果は作者の説明で、独立した検証結果は確認できていない。

## 依存関係

- READMEの手順では、Python 3.10以上と `skills/designfirst-pro/cad/requirements.txt` に記載されたPython依存関係を使う。AutoCAD連携によるDWG出力にはWindows版AutoCADが必要とREADMEにある。

## 実行条件

- READMEではClaude Code、Codex、Cursor、Antigravity、Cline、WorkBuddy等のエージェントツールでの利用を案内。技能を `~/.agents/skills/designfirst-pro` に配置し、CAD依存関係を導入した後、`selftest.py` を実行する手順がある。READMEはAutoCADなしでもDXF・ベクトルPDF・Word資料を出力できると主張しているが、その動作は独立確認されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを取得し、`skills/designfirst-pro` を `~/.agents/skills/designfirst-pro` にコピーする。2. `pip install -r ~/.agents/skills/designfirst-pro/cad/requirements.txt` を実行する。3. `python ~/.agents/skills/designfirst-pro/cad/scripts/selftest.py` で自検する。利用時はプロジェクトに底図（DWGまたはDXF）と資料を置き、README記載のトリガー文で依頼する。

## 変更履歴

- 2027-01-02: 初回登録
