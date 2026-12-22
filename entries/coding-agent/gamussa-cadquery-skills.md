---
name: "cadquery-skills"
genre: "coding-agent"
url: "https://github.com/gAmUssA/cadquery-skills"
repo: "gAmUssA/cadquery-skills"
license: "MIT"
stars: 6
language: "Python"
created: "2026-08-09"
updated: "2026-09-30"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 14
size_kb: 78
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134106946256994538"]
fetched_at: "2026-12-22T16:17:06.331559+00:00"
---

# cadquery-skills

## 出来ること

- READMEによると、CadQueryによるパラメトリックなコードCAD向けに、要件分析と部品分解、CadQueryコード生成、Assemblyの拘束配置、STL・STEPなどへのエクスポート、Gitによる設計版管理を支援する5つのスキルを含む。README記載の機能説明であり、実機での生成品質や製造適合性は確認していない。

## 目的・背景

- READMEは、CodexとClaude Codeで使えるCadQueryスキル集として説明している。元はVS Code拡張向けのスキルで、ライブ3Dビューアや拡張コマンドへの依存を減らし、エージェントのファイル操作や単独スクリプト向けに調整したとしている。

## 依存関係

- README記載の要件は、CadQueryをインストールしたPython環境。Python 3.12を推奨し、CadQueryのOCP wheelが最新Pythonへの対応に遅れる場合があるとしている。例として `uv add cadquery` または `pip install cadquery` を示している。

## 実行条件

- Codexではリポジトリをmarketplaceに追加してプラグインを導入する方法、またはスキルフォルダをプロジェクトの `.agents/skills/` にコピーする方法が記載されている。Claude Codeではmarketplace経由の導入、または `.claude/skills/` へのコピーを案内している。GUIは不要で、ヘッドレススクリプトからSTL/STEPを出力する想定。READMEはテスト用の鉛筆立てモデルで空洞、壁・底の寸法、STL/STEP出力を確認すると説明しているが、このレビューでは実行していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codexのプラグイン導入例：`codex plugin marketplace add gAmUssA/cadquery-skills`、続けて `codex plugin add cadquery-skills@cadquery-skills`。プロジェクト単位で使う場合は、`skills/` 内のフォルダを `.agents/skills/` にコピーして新しいCodexセッションを開始し、`$cad-planner` などで呼び出すかCAD作業を説明して自動選択させる。

## 変更履歴

- 2026-12-22: 初回登録
