---
name: "Engramer"
genre: "rag"
url: "https://github.com/Summer110622/Engramer"
repo: "Summer110622/Engramer"
license: "MIT"
stars: 53
language: "Python"
created: "2026-12-18"
updated: "2026-12-18"
forks: 2
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 1611
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はTransformer中間層への挿入を機能として挙げるが、READMEは内部層を変更せず出力ロジットに補正を適用すると説明している。投稿対象版とREADME記載版の違いは確定できない。 投稿は中間層への挿入を主な機能として挙げていますが、READMEは「Engramer applies corrections to output logits and leaves the Transformer's internal layers unchanged」と説明しています。中間層挿入の主張は確認できず、対象バージョンの違いを含め確定できません。投稿のベンチマーク値は独立検証されていません。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/summerAI_O/status/2133912529776656519"]
fetched_at: "2026-12-19T03:22:43.403296+00:00"
---

# Engramer

## 出来ること

- READMEでは、Engramerを疎な次トークン補正メモリとして説明しています。Hugging Face Transformersで生成時に使う方法、意味検索による言い換えプロンプトのルーティング、PEFT向けの近似LoRA出力が記載されています。READMEによれば補正は出力ロジットに適用され、Transformer内部層は変更しません。

## 目的・背景

- Engram論文に着想を得て、知識をモデルの重みから分けて管理する設計です。READMEは、疎な補正を既存モデルの生成に適用する方法と、意味検索やLoRA出力の用途を説明しています。

## 依存関係

- READMEの導入例は `python -m pip install -e '.[hf]'` を使います。例ではHugging FaceのTransformers、トークナイザーとモデルを使い、意味検索例ではMiniLMEncoderも使用します。初回実行時、例は固定された公開SmolLM2およびMiniLMチェックポイントをダウンロードします。

## 実行条件

- READMEはPythonでの利用例を掲載しています。学習用コードではモデルとトークナイザーの語彙を一致させる必要があります。モデルを指定する残差学習には、同じモデル・トークナイザーを使う前提があります。初回ダウンロードを避ける場合はローカルパスを指定する例があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのソースディレクトリで `python -m pip install -e '.[hf]'` を実行し、`python examples/semantic003.py "What color badge is used in office 042?"` を実行します。READMEによれば例は64件の架空レコードを使用し、初回に公開チェックポイントをダウンロードします。

## 変更履歴

- 2026-12-19: 初回登録
