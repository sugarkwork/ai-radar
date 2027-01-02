---
name: "AI Skills Blender"
genre: "coding-agent"
url: "https://github.com/SamuelAsherRivello/ai-skills-blender"
repo: "SamuelAsherRivello/ai-skills-blender"
license: "MIT"
stars: 20
language: "Python"
created: "2026-09-29"
updated: "2026-10-23"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 10
size_kb: 255056
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2139013799357083678"]
fetched_at: "2027-01-02T08:24:17.416887+00:00"
---

# AI Skills Blender

## 出来ること

- Blenderで3Dアセットを作成、調整、レンダリングするための再利用可能なスキルを提供する。READMEにはCodex用の個別にキュレーションされたパッケージとClaude Code用パッケージが記載されている。参照例では、主題、カメラ、照明、色、参照画像、成果物を指定し、編集可能なBlenderシーンと1920×1080 PNGプレビューを依頼する。

## 目的・背景

- 既存の公式Blender Lab MCPと組み合わせて、AIクライアントからBlenderアセットの作成・調整・レンダリングを支援するスキルを再利用するためのリポジトリ。共有スキル、クライアント別パッケージ、カメラ・色・照明・レンダリングの視覚参照、完成例を収録するとREADMEに記載されている。

## 依存関係

- README記載の依存要素はBlender、公式Blender Lab MCP、CodexやClaudeなどのAIクライアント。スキルを使う前にBlenderをインストールし、利用するAIクライアントで公式Blender MCP接続を設定する手順が案内されている。

## 実行条件

- READMEではWindows向けにPowerShellインストーラーを案内し、他プラットフォームでは対象クライアント用のスキルフォルダーを所定の配置先へコピーする方法を示している。Windowsの例ではPowerShellインストーラーをDryRunで確認してから実行する。個別のBlender・MCP・AIクライアントの対応バージョンはREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. CodexまたはClaude Codeのパッケージを選ぶ。2. Windowsではリポジトリのルートから該当するインストーラーを`-DryRun`付きで実行して配置先を確認し、その後通常実行する。3. Blenderをインストールし、利用するAIクライアントで公式Blender MCP接続を設定する。4. クライアント上でCodexは`$skill-name`、Claude Codeは`/skill-name`でスキルを呼び出し、必要に応じて参照画像や出力条件を依頼に含める。

## 変更履歴

- 2027-01-02: 初回登録
