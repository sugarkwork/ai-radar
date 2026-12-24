---
name: "fal-3d-unreal"
genre: "3d-motion"
url: "https://github.com/blendi-remade/fal-3d-unreal"
repo: "blendi-remade/fal-3d-unreal"
license: "unknown"
stars: 68
language: "C++"
created: "2026-03-04"
updated: "2026-09-02"
forks: 6
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4812
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスはGitHub API上で不明。READMEにもライセンス条件の記載がないため、利用・改変・再配布の条件は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2136001430872117423"]
fetched_at: "2026-12-24T12:14:22.518514+00:00"
---

# fal-3d-unreal

## 出来ること

- Unreal Engine 5.5の実行中にテキストまたは画像からキャラクターを生成し、fal.ai経由でMeshy-7の3D生成・リギング・アニメーションを呼び出す構成。生成したGLBをglTFRuntimeで読み込み、プレイヤーキャラクターのメッシュと移動アニメーションを切り替える。READMEには歩行、走行、ジャンプ、スプリント、戦闘アニメーションの操作例と、直近5体の履歴保存が記載されている。

## 目的・背景

- プロンプトや画像から生成したキャラクターをUnreal Engine内で使い、生成から操作までを実行時に行うサンプル。UIはC++で構築され、Blueprintのウィジェットを使わない構成と説明されている。

## 依存関係

- README記載の前提はUnreal Engine 5.5、fal.ai APIキー、glTFRuntimeプラグインのサブモジュール。スターターコンテンツとCharacters素材はリポジトリに含まれず、UE5 Third Personテンプレートからコピーする手順が示されている。

## 実行条件

- fal3DDemo.uprojectをUnreal Editorで開き、fal3DDemo/にFAL_KEYを設定した.envファイルを置くか、OS環境変数FAL_KEYを設定する。READMEではfal.aiのキーを利用し、Meshyはfal経由で呼び出す構成としている。APIの料金や無料枠は添付READMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone --recursive https://github.com/blendi-remade/fal-3d-unreal.git`で取得する。再帰取得はglTFRuntimeサブモジュールのために必要とREADMEに記載。2. UE5 Third Personテンプレートから`Characters/`と`StarterContent/`を`fal3DDemo/Content/`へコピーする。3. `fal3DDemo/`に`.env`を作成して`FAL_KEY`を設定する。4. `fal3DDemo/fal3DDemo.uproject`を開き、Play後にPキーでパネルを表示する。テキスト経路では説明文と任意のT-pose設定を入力して生成し、画像経路ではPNG/JPGを選択して生成する。README記載の待ち時間は数分。

## 変更履歴

- 2026-12-24: 初回登録
