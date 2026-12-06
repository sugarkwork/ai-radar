---
name: "vlm-judged-pen-trace"
genre: "image-gen"
url: "https://github.com/nekomimianko/vlm-judged-pen-trace"
repo: "nekomimianko/vlm-judged-pen-trace"
license: "MIT"
stars: 28
language: "Python"
created: "2026-12-05"
updated: "2026-12-06"
forks: 0
open_issues: 0
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 15
size_kb: 1784
archived: false
flags: ["unverified"]
risk_notes: "README記載の動作・比較・処理時間・品質評価は独立検証していない。作者は Claude Fable/Opus と Gemini Neon で試験したと記載している。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/rurirrru/status/2129387867713712587"]
fetched_at: "2026-12-06T10:36:18.365379+00:00"
---

# vlm-judged-pen-trace

## 出来ること

- マンガ風画像から、滑らかなスプラインを使ったベクターストロークを生成する。決定的トレーサが線やベタを処理し、VLMは線の統合可否・トーン境界・質感のまとまりなどを判断して選択式のops.jsonを作る。JSONとCLIP STUDIO PAINT用.clipを出力する。

## 目的・背景

- 元プロジェクトのピクセル単位の再現重視から、元絵の小さな変更を許容して、自然で綺麗なペン運びのストロークを作る方針へ変更したとREADMEは説明する。座標生成は決定的アルゴリズムが担い、VLMは意味判断を行う設計。

## 依存関係

- README記載のPython依存パッケージはnumpy、scipy、scikit-image、opencv-python-headless、pillow。判定工程にはスキルを実行できるLLM/VLMエージェントが必要。出力.clipの確認にはCLIP STUDIO PAINTが必要だが、READMEによればJSONは単独でも利用できる。

## 実行条件

- READMEはPython 3と依存パッケージ、対応するスキルを読めるLLM/VLMエージェントを挙げる。Claude Codeは.claude/skills/pen-judge/、agy/Codexなどは.agents/skills/pen-judge/を読むと記載。入力は線・ベタ・トーンを含むマンガ風PNGを想定。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: リポジトリをcloneし、Python仮想環境を作成してrequirements.txtをインストールする。画像とリポジトリをエージェントに渡し、「pen-judge スキルで画像をトレースして。出力は out/job にして」と依頼する。下書き生成後、VLMがjudge_sheet.pngとmerge_atlas.pngを見てops.jsonを作成し、apply_ops.pyで反映する。最終出力を人がCLIP STUDIO PAINTで確認・修正する。

## 変更履歴

- 2026-12-06: 初回登録
