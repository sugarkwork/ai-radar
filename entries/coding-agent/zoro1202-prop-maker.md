---
name: "Prop-Maker"
genre: "coding-agent"
url: "https://github.com/Zoro1202/Prop-Maker"
repo: "Zoro1202/Prop-Maker"
license: "MIT"
stars: 3
language: "Python"
created: "2026-12-29"
updated: "2026-12-30"
forks: 1
open_issues: 0
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 12
size_kb: 42744
archived: false
flags: ["unverified"]
risk_notes: "READMEは、掲載画像がレビュー・調整済みレシピの例であり、単一プロンプトの生成結果は異なり得ると説明しています。小型または能力の低いAIモデルでは比率やエッジループ、パーツ分離を誤る場合があります。AIモデル別の品質や、記載手順の実用性・再現性は独立確認していません。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/CY160909/status/2138066208653971731"]
fetched_at: "2026-12-30T17:45:58.940183+00:00"
---

# Prop-Maker

## 出来ること

- Blenderで編集可能なゲーム用小物を作るAgent Skillです。Claude Code、Codexなど対応エージェントで利用でき、Pythonレシピは端末からも実行できます。READMEは、Python 3.10以降で寸法・接続の検証や基本MTL色付きOBJ形状の下書き出力、Blender 4.5 LTS / 5.2 LTS / 5.3でUV展開、交差チェック、PBRマップのベイクと一式の書き出しができると説明しています。出力例には編集可能なBlenderモデル、可動部ごとのピボットを持つFBX、PBRテクスチャ埋め込みGLB、BaseColor・Normal・ORM・Maskテクスチャが挙げられています。Unity 6 with URP向けのリンクPrefab化も任意機能として記載されています。

## 目的・背景

- ゲーム小物の制作経験をエージェントの作業手順に取り入れ、寸法、接続、可動部、カメラ距離などを考慮した編集可能な素材の作成を支援することを目的としています。READMEの例では、カートの車輪ごとの独立ピボットや、エンジンの形状・部品構成を指定しています。作者は、モデル品質がAIモデルの能力により異なり、画像はレビュー・調整済みレシピの例だと明記しています。

## 依存関係

- README記載の実行条件は、Python 3.10以降。Blenderで完全な出力を作る場合はBlender 4.5 LTS、5.2 LTS、または5.3が必要です。READMEはBlenderにPythonとNumPyが含まれると説明しています。Unity 6 with URPは任意のPrefab化に記載されています。

## 実行条件

- 配布ZIPを展開して、利用するエージェントのスキルフォルダに `prop-maker/SKILL.md` が含まれるように配置します。ソースから導入する場合はリポジトリのルートで `python install.py shared` などエージェントに対応するコマンドを実行します。検証またはOBJ下書き出力はPython 3.10以降で実行でき、UV・PBRベイクを含む一式の出力には対応するBlender版が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで `python prop-maker/scripts/make.py --validate-only` を実行して検証するか、`python prop-maker/scripts/make.py --draft-obj --out ./shape-draft` でOBJ下書きを出力します。Blenderで一式を出力する例は `blender --background --factory-startup -t 4 --python-exit-code 1 --python prop-maker/scripts/make.py -- --out ./example-output --size 4096` です。出力後は `example-output/index.html` を開いて確認します。READMEによればOBJ下書きにはUV、ベイク済みテクスチャ、ピボットメタデータ、レイアウトは含まれません。

## 変更履歴

- 2026-12-30: 初回登録
