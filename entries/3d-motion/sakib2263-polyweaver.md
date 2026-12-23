---
name: "PolyWeaver"
genre: "3d-motion"
url: "https://github.com/Sakib2263/polyweaver"
repo: "Sakib2263/polyweaver"
flags: ["unverified"]
risk_notes: "unverified：生成品質、接地精度、トークン削減率などの実用性・再現性は未確認。Unity 6による認証は任意。ライセンスはREADMEによると個人・非商用利用向けで、商用利用および改変版・派生版は禁止。 GitHub APIでライセンスを確認できていません。"
stars: 10
forks: 0
open_issues: 0
size_kb: 24815
language: "unknown"
created: "2026-12-01"
updated: "2026-12-16"
archived: false
license: "unknown"
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2133902607634575431"]
fetched_at: "2026-12-23T11:23:02.710793+00:00"
---

# PolyWeaver

## 出来ること

- READMEによると、Blenderでスタイライズドな3Dモデルを生成し、リグとIdle、Walk、Run、Jump、Wave_Greetのアニメーションを付与する。Studioではモデルの比較、部位ごとの色変更、スタイル変更が可能。Unity 6での確認や外部メッシュの取り込みにも対応すると説明されている。

## 目的・背景

- AIエージェントからゲーム用キャラクターや小物を作成し、ローカルで確認・調整するためのツール。Blenderを中心に、任意のUnity 6検証とWebGLプレビューを組み合わせる。

## 依存関係

- README記載の構成はBlender 5.2+/5.3、Python 3.10+、Node.js 18+。Unity 6は任意。AIアプリとの連携方法は利用するアプリによって異なる。

## 実行条件

- Windows 10/11、macOS、Linux向けのセットアップ方法が記載されている。依存ツールの自動導入にはOSに応じてwinget、Homebrew、snapを利用する。Unity 6は自動導入されない。READMEでは個人・非商用利用に限定されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを用意し、Python環境で `python setup.py --install-missing` を実行する。必要なツールの導入を確認する。
2. Windowsでは `Launch PolyWeaver Studio.cmd` を開く。連携済みAIアプリからStudioを開く方法もある。
3. Studioの「+ Create」でモデルを説明し、Generateを選ぶ。AIツールを直接利用できない場合はCopy Agent Handoffで指示をコピーする。
4. 3D Viewportでモデルとアニメーションを確認し、必要に応じてPart Colorsで色を変更する。Unity 6導入済みならCertify in Unity 6も利用できる。

## 変更履歴

- 2026-12-23: 初回登録
