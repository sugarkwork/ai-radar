---
name: "PixelKiln"
genre: "image-gen"
url: "https://github.com/gfargo/pixelkiln"
repo: "gfargo/pixelkiln"
license: "MIT"
stars: 11
language: "TypeScript"
created: "2026-07-29"
updated: "2026-12-11"
forks: 3
open_issues: 4
commits_30d: 52
commit_cadence: "daily"
commits_90d: 100
size_kb: 245963
archived: false
flags: ["unverified"]
risk_notes: "添付READMEは途中で切れているため、ここに含まれない詳細な実行条件や依存関係は確認できていません。プロバイダーの動作状況やテスト結果はREADMEの作者による記述で、独立検証ではありません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2138266362145587678"]
fetched_at: "2026-12-30T23:53:32.914088+00:00"
---

# PixelKiln

## 出来ること

- マニフェストで素材、スタイル、生成器、予算、出力先を定義し、生成前に変更点や不足素材、予算見積もりを確認できます。生成ジョブの送信・ポーリング・取得を行い、ローカルの候補シートで画像やアニメーションのフレームセットをレビューします。生成結果と手修正したファイルの記録を保持し、AsepriteシートJSON、Godot SpriteFramesなどへの出力機能もREADMEに記載されています。

## 目的・背景

- 生成画像、プロンプト、出力ファイルの由来を対応づけ、変更した素材だけを扱えるようにする制作パイプラインです。READMEでは、プロバイダー呼び出しや画像の選択はCLIと人が扱い、モデルが実行対象や採用画像を選ばない設計と説明されています。

## 依存関係

- READMEはPixelLabを本番バックエンド、Retro Diffusion、セルフホストComfyUI、Scenarioを実験的バックエンドとして挙げています。Nodeのバージョンを示すnpmバッジへのリンクもありますが、添付範囲には具体的な必要バージョンや依存パッケージ一覧がありません。

## 実行条件

- READMEにはnpmでの公開とCLIワークフローが記載されています。各バックエンドのアカウント要件、料金、APIキー条件、必要なNode.jsバージョンなど、実行に必要な詳細条件は添付範囲から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの説明に沿った基本の流れは、マニフェストで素材・生成器・予算・出力を定義し、計画と変更点を確認して生成、ローカル候補シートで採用結果を選び、承認したファイルをゲーム向け形式に出力することです。個別コマンドの完全な手順は添付READMEの確認範囲に含まれていません。

## 変更履歴

- 2026-12-31: 初回登録
