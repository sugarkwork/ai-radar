---
name: "Brick Flow Agent"
genre: "other"
url: "https://github.com/ninjarz/brick-flow-agent"
flags: ["unverified"]
risk_notes: "READMEの短縮デモは simulated model responses を使用したと記載。実機での独立検証は未確認。任意のAI生成では、設定したエンドポイントへプロンプトと添付画像を送信するとREADMEに記載されている。"
repo: "ninjarz/brick-flow-agent"
stars: 7
forks: 1
open_issues: 0
size_kb: 75950
language: "TypeScript"
created: "2026-06-12"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2136159987051479413"]
fetched_at: "2026-12-24T21:47:40.227122+00:00"
---

# Brick Flow Agent

## 出来ること

- READMEによると、ブラウザー上でブリックモデルを開いて個々のピースを編集できる。JSON、LDraw/MPD、OBJを読み込め、LEGO互換パーツまたはMinecraft風ブロックで制作できる。Build Manualで組み立てを段階ごとに表示し、Stability Labで風・大雨・地震への構造の反応を確認できる。対応するテキスト依頼では、LEGO agentic modeがレシピを選び、ローカルコンパイラーが組み立てる。

## 目的・背景

- READMEでは、既存モデルの編集、ゼロからの制作、プロンプトまたは参照画像からの開始に使えるブラウザー上の3Dブリック制作ワークスペースとして説明されている。

## 依存関係

- ローカル起動にはGitとNode.js 20以降（npmを含む）が必要。依存関係はpackage-lock.jsonに固定され、READMEはnpm ciで導入する手順を示している。

## 実行条件

- README記載の手順は、リポジトリをcloneし、npm ciの後にnpm run devを実行する方法。エディターと内蔵モデルはアカウントやAPIキーなしで利用可能とされる。任意のAI生成には、ConfigでOpenAI互換エンドポイント、モデル名、APIキーを設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitとNode.js 20以降を用意し、公式READMEの手順でリポジトリをcloneしてnpm ci、npm run devを実行する。表示されたViteのURLを開き、Asset Libraryからモデルを読み込むか、Configで任意のAI生成を設定する。

## 変更履歴

- 2026-12-24: 初回登録
