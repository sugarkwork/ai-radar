---
name: "Patalight"
genre: "other"
url: "https://github.com/Slyre/patalight"
flags: ["unverified"]
risk_notes: "READMEにリポジトリのライセンス記載がなく、API上もライセンスはunknownです。コードや素材の利用条件は確認できていません。READMEの測定例は作者の報告で、実際のモデル出力に対する閾値の有効性は未確認です。 GitHub APIでライセンスを確認できていません。"
repo: "Slyre/patalight"
stars: 1
forks: 0
open_issues: 0
size_kb: 470637
language: "TypeScript"
created: "2026-12-12"
updated: "2026-12-13"
archived: false
license: "unknown"
commits_30d: 15
commits_90d: 15
commit_cadence: "weekly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2133857303182934105"]
fetched_at: "2026-12-24T05:42:07.062313+00:00"
---

# Patalight

## 出来ること

- READMEによると、Patalightは収集した光を持つ生き物5体で自動戦闘するオフライン対応ゲームです。16系統・48体の生き物が登場します。リポジトリには、Nano Banana 3のスプライト画像を整形・検査するCLIツールも含まれます。

## 目的・背景

- 作者は、生成モデルがプロンプト指定と異なるグリッドで画像を出力することや、滑らかなイラストをピクセルアートとして扱えない場合があることを説明しています。`nettoyer`は検出したグリッドと色を使って画像をゲーム用キャンバスに整え、測定値に基づいて受け入れ可否を判断します。作者は、実際のモデル出力での閾値確認は今後の課題としています。

## 依存関係

- READMEでは、ゲームにNode.js 22以上が必要とされています。パッケージ構成では、ゲーム表示にPhaser 4とViteを使用し、CLIツールはゲームのコアおよびデータパッケージに依存すると説明されています。

## 実行条件

- README記載の開発起動手順は`npm install`の後に`npm run dev`です。CLIは`npm run outil -- <コマンド>`形式で実行します。生成画像の整形には`npm run outil -- nettoyer <画像パス>`、一括処理には`npm run outil -- planche <画像パス> --noms <番号列>`を使います。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 22以上を用意し、リポジトリで`npm install`を実行します。
2. `npm run outil -- nettoyer ressources/brut/exemple-synthese.png`でスプライトを整形します。
3. 必要に応じて`--grille`、`--toile`、`--rampes`、`--seuil`などを指定します。
4. 出力されたPNGと測定JSONを確認します。READMEでは、`nettoyer`はグリッドの鮮明さが不足する画像や、クリーチャーが96×96ピクセルを超える画像を拒否すると説明されています。

## 変更履歴

- 2026-12-24: 初回登録
