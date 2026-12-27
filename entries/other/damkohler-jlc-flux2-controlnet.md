---
name: "JLC Flux2 ControlNet for ComfyUI"
genre: "other"
url: "https://github.com/Damkohler/JLC-Flux2-ControlNet"
repo: "Damkohler/JLC-Flux2-ControlNet"
license: "MIT"
stars: 26
language: "Python"
created: "2026-07-06"
updated: "2026-12-26"
forks: 4
open_issues: 0
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 18
size_kb: 129793
archived: false
flags: ["unverified"]
risk_notes: "README抜粋からは、必要なComfyUIの版、個別のモデル入手先や必要なGPU条件を確認できないため不明。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/twryunosuke/status/2137023607025070590"]
fetched_at: "2026-12-27T10:12:02.660751+00:00"
---

# JLC Flux2 ControlNet for ComfyUI

## 出来ること

- ComfyUIにFLUX.2-dev Fun ControlNet Unionのサイドモデルを統合するカスタムノード。単一ControlNetの適用、独立設定した最大4系統のControlNet合成、最大10枚の参照画像を使う条件付け、マスク対応インペイントをREADMEで案内している。対象チェックポイントにBF16と互換性のある混合FP8/BF16を挙げ、自動的な条件付け準備とキャッシュにも対応すると説明している。

## 目的・背景

- READMEは、FLUX.2本体やサンプラーを置き換えず、ComfyUIのモデル読み込み、サンプリング、フック、オフロード、クリーンアップの経路を使う方針を説明している。複数ControlNetの枝は再帰的に連結せず、共有サイドモデルを使って個別に評価する設計としている。これらはREADMEに記載された設計説明であり、独立した動作検証ではない。

## 依存関係

- READMEはComfyUIカスタムノードとして説明し、例ではDWPoseやDepth Anything V2などを使用している。例を再現する際はREADME記載の入力画像をComfyUI/input/に置き、ローカルに導入したモデルを選ぶよう案内している。必要なComfyUIの版や依存パッケージの完全な一覧は、提示されたREADME内容から確認できない。

## 実行条件

- READMEのバッジにはPython 3.10以上とある。ComfyUI上で利用する構成だが、必要なComfyUI版、具体的なGPU・メモリ条件は提示されたREADME内容から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例を使う場合は、Example 01から始める。リンクされた入力画像を元のファイル名のままComfyUI/input/にコピーし、手元に導入済みのモデルを選択して、ワークフロー内のMarkdown Noteに従う。READMEにはPNG形式のワークフロー、JSONワークフロー、生成結果画像へのリンクが案内されている。

## 変更履歴

- 2026-12-27: 初回登録
