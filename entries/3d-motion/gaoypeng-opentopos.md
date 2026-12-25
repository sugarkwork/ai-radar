---
name: "OpenTopos"
genre: "3d-motion"
url: "https://github.com/gaoypeng/opentopos"
repo: "gaoypeng/opentopos"
flags: ["unverified"]
risk_notes: "研究プレビュー段階で、作者は形状生成の不安定さを明記している。ライセンスは取得資料から確認できず、利用・再配布条件は不明。 GitHub APIでライセンスを確認できていません。"
stars: 18
forks: 2
open_issues: 0
size_kb: 11950
language: "Python"
created: "2026-05-30"
updated: "2026-06-21"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2136084489616974305"]
fetched_at: "2026-12-25T01:19:54.014696+00:00"
---

# OpenTopos

## 出来ること

- テキストと任意の参照画像から、Blenderで実行する複数ファイルのPythonプロジェクトを生成する。部品別の形状、関節定義、組み立てコードを出力し、ヘッドレス実行で多視点レンダー、GLB、URDFを生成する。部品の境界ボックスを検査する `topos inspect` と、画像モデルの採点に基づく修正ループを備えるとREADMEは説明している。

## 目的・背景

- 作者は、生成したbpyコードを編集・再実行できる形で残し、部品の浮きや寸法のずれを検査する設計を採用している。設計ファイル `design.json` に部品ごとの境界ボックスを定義し、組み立て時に5 mmの許容差で照合する。

## 依存関係

- Pythonプロジェクトのインストール、Blender 5.0以上、コーディングエージェントCLIが必要。既定はClaude CLIで、Gemini CLIとCodex CLIも選択可能とされる。画像に基づくテクスチャ生成には任意でGemini APIキーを設定する。生成済みPythonプロジェクトはフレームワーク依存なしとREADMEに記載されている。

## 実行条件

- BlenderをPATH上に置くか、`vendor/blender/` に配置する。`blender.binary` で絶対パスまたはプロジェクト相対パスを指定できる。READMEの手動配置例はLinux向け。Windowsでの動作条件は取得範囲では確認できない。Claude CLIの利用にはログインとサブスクリプションまたはAPIキーが必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、リポジトリを取得して `pip install -e .` を実行する。Blenderと利用するエージェントCLIを準備し、`topos doctor` で環境を確認する。`topos make "a 6-drawer steel tool cabinet"` で生成し、必要に応じて `topos inspect <slug>` で組み立てを検査する。

## 変更履歴

- 2026-12-25: 初回登録
