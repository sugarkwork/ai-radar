---
name: "Open Maker"
genre: "other"
url: "https://github.com/afterlight-engineering/open-maker"
repo: "afterlight-engineering/open-maker"
license: "AGPL-3.0"
stars: 159
language: "Python"
created: "2026-12-23"
updated: "2026-12-26"
forks: 11
open_issues: 7
commits_30d: 88
commit_cadence: "daily"
commits_90d: 88
size_kb: 19178
archived: false
flags: ["unverified"]
risk_notes: "READMEではベータ版とされている。機能の説明は作者の記載に基づき、実機での動作や出力品質は独立確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2136701909746766021"]
fetched_at: "2026-12-26T18:37:20.569649+00:00"
---

# Open Maker

## 出来ること

- READMEによると、AIがパラメトリックCADモデルを作成し、STL・3MF・STEP形式で出力する。文章のほか写真、スケッチ、PDF、3Dファイルを入力でき、寸法変更、部品の分解表示、動作表示、印刷時に起きやすい問題の確認などを備えると作者は説明している。これらはREADME上の機能説明であり、独立した動作確認ではない。

## 目的・背景

- 作者は、既存のClaude 3D BuildsがClaude内で動作し有料プランを必要とすることを挙げ、自分のPC上で既に使っているAIと動かせるオープンソースの代替として開発したと説明している。READMEではベータ版とされている。

## 依存関係

- READMEでは、ターミナルから起動する方法にNodeが必要とされている。Claude Code、Codex、Cursor、OpenCode、またはAnthropic APIキーを利用する方法が記載されている。各AIの利用条件やAPI利用料金は、添付READMEの範囲では確認できない。

## 実行条件

- READMEにはMacおよびWindows向けの利用方法が記載されている。ターミナルでは `npx open-maker` を実行する。Nodeがない場合の別手順や、Mac・Windows向けアプリのダウンロード案内もある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Nodeを用意し、MacのTerminalまたはWindowsのCommand Promptで `npx open-maker` を実行する。READMEは、Macではブラウザーで開き、Windowsではアプリがインストールされて起動すると説明している。

## 変更履歴

- 2026-12-26: 初回登録
