---
name: "qiaomu-3d"
genre: "3d-motion"
url: "https://github.com/joeseesun/qiaomu-3d"
repo: "joeseesun/qiaomu-3d"
license: "GPL-3.0"
stars: 58
language: "Python"
created: "2026-12-05"
updated: "2026-12-05"
forks: 5
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 14360
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2130195679590912458"]
fetched_at: "2027-01-02T03:11:04.256491+00:00"
---

# qiaomu-3d

## 出来ること

- Formaエンジンを同梱したAgent Skills対応ツール向けの3Dモデリング用スキル。エージェントが短いパラメトリックスクリプトを作成し、モデルを生成して水密性などを検査、前・右・上・等角の4視点プレビューを出力するとREADMEに記載。STL、3MF、GLB、STEP、OBJ、寸法付きSVGへの書き出しと、回転表示できる単一HTMLの生成にも対応するとされる。READMEは生成物を多面体メッシュと説明し、STEPもNURBSを含む精密CADではなく平面片の形状としている。

## 目的・背景

- 機械部品や日用品など、寸法を数値で調整しやすい形状の作成を想定。READMEの例では、スクリプトの数値を変更して形状を再生成し、メッシュ検査とプレビューを確認する流れを示している。READMEに記載された機能・用途であり、独立した動作検証は行っていない。

## 依存関係

- Agent Skills対応のAIツールが必要。macOS Apple SiliconまたはLinux x86_64/aarch64では同梱ネイティブエンジンを使用し、WindowsまたはIntel MacではNode.js 18以上がWASM実行に必要。HTMLビューアー生成にはPython 3が必要で、ビューアー表示時はCDNからthree.jsを読み込むためインターネット接続が必要とREADMEに記載。

## 実行条件

- README記載の導入コマンドは `npx skills add joeseesun/qiaomu-3d`。MCPサーバーとして使う場合は、インストール先の `scripts/forma3d.sh` を `--mcp` 引数付きで起動する設定例がある。モデル生成では水密性検査を有効にする運用を案内し、複数部品を書き出す際は `--scene` を指定するよう記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Agent Skills対応ツールに `npx skills add joeseesun/qiaomu-3d` で導入する。
2. 「四つのねじ穴がある取付ブラケットを作り、mm単位でSTLを書き出す」などと依頼する。
3. 生成された `.forma` スクリプト、四視点プレビュー、形状検査結果を確認し、必要なら寸法値を変更して再生成する。
4. 用途に応じてSTL、3MF、GLB、STEP、OBJ、SVGを選んで出力する。

## 変更履歴

- 2027-01-02: 初回登録
