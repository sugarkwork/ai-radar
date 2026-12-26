---
name: "blender-ai-character-skill"
genre: "3d-motion"
url: "https://github.com/donk569/blender-ai-character-skill"
repo: "donk569/blender-ai-character-skill"
license: "MIT"
stars: 22
language: "Python"
created: "2026-11-02"
updated: "2026-12-05"
forks: 2
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 3
size_kb: 578
archived: false
flags: ["unverified"]
risk_notes: "README内の成功例・測定値・効果はリポジトリ作者の報告であり、独立した実測として確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/plattypuus/status/2132287263992148177"]
fetched_at: "2026-12-26T20:50:13.664747+00:00"
---

# blender-ai-character-skill

## 出来ること

- Blender内でキャラクターのモデル、骨格、アニメーションを作る工程を支援するPythonスクリプト群。体型を測定して骨格仕様を生成し、骨の落点をメッシュに合わせ、包絡ウェイトでスキニングする構成。画像からのモデル生成は内蔵経路、任意のコマンドラインツール、Pythonフック、または既存モデルを利用できる。各段階で人が結果を確認してから次へ進む。

## 目的・背景

- READMEは、異なる体型や画像から生成されたメッシュで起きる骨格位置、ウェイト、アニメーションの問題に対し、測定・フィット・段階確認を含む再利用可能な工程を示す。複雑な分層服の包絡ウェイトによる伸び、極端な体型での骨格テンプレートの限界、手指・表情骨の不在などを既知の制約として挙げている。数値例や改善効果は作者の報告。

## 依存関係

- READMEに記載された前提はBlender 4.2以上。socket bridgeを使う場合は、サービスを有効にしたBlenderとmcp-for-blenderプラグイン（addon名 blender_mcp）が必要。プラグインを使わず、Blenderをバックグラウンド起動してPythonスクリプトを実行する方法も記載されている。画像生成バックエンドは任意のCLI、Pythonフック、既存モデルにも差し替え可能。

## 実行条件

- READMEの段階1例では、三面図画像と高さ・名前を指定して scripts/run_stage1.py を実行する。段階1は画像切り出し、モデル生成または既存モデルの取り込み、四視点レンダーを行い、結果を確認してから骨格段階へ進む。後続の骨格・スキニング・アニメーション段階はローカルで実行できるとREADMEに記載。WorkBuddy経路のBUDDY_TOKENはホスト実行時に渡される短期資格情報と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Blender 4.2以上を用意する。2. 三面図画像を scripts/run_stage1.py に渡し、必要に応じて --height、--name、--backend command、--cmd、--hook、または --model を指定する。3. 出力された四視点レンダーを確認し、問題なければ骨格段階へ進む。4. README記載の measure、archetypes、fit_rig、rig_build、weights 等を使って測定・骨格生成・フィット・スキニングを行い、姿勢やX線表示を確認する。5. アニメーションを作成し、最終GLBとプレビューを出力する。READMEはこの段階確認を必須の運用として説明している。

## 変更履歴

- 2026-12-26: 初回登録
