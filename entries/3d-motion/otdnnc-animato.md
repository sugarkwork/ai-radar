---
name: "Animato"
genre: "3d-motion"
url: "https://github.com/otdnnc/Animato"
repo: "otdnnc/Animato"
license: "unknown"
stars: 22
language: "TypeScript"
created: "2026-06-03"
updated: "2026-06-03"
forks: 6
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3242
archived: false
flags: ["unverified"]
risk_notes: "READMEは「one-shot accuracy」「first try」などの精度をうたっていますが、独立した動作・精度確認は添付資料から確認できません。READMEはアップロード元ファイルをアニメーション版で上書きすると説明しています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/cutetoxicguy/status/2138696701305373016"]
fetched_at: "2027-01-01T07:30:06.689948+00:00"
---

# Animato

## 出来ること

- リグ済みモデルを読み込み、骨格、ボーン名・親子関係・ローカル軸、シーン単位、既存アニメーションなどを含むプロンプトを生成する。AIが短いBlender Python（bpy）スクリプトを書き、キーフレームとフレーム範囲を設定する。bpyでアニメーションをモデルファイルへ焼き込み、ブラウザーのthree.jsビューアーで再生する。README記載の入出力形式はFBX、glTF/GLB、OBJ。

## 目的・背景

- READMEは、AIの役割を短いbpyスクリプトの生成に絞り、モデル読み込み・ベイク・書き出しをローカルCPU上で行う設計として説明している。AIへの指示を手動でコピー・ペーストする方法と、Gemini API連携による方法を記載。精度や費用に関するREADMEの評価は作者の説明であり、独立確認はない。

## 依存関係

- README記載: Python 3.13、uv、bpy、FastAPI。フロントエンドのビルドにはNode.js 20+とVite/Reactを使用し、bunまたはnpmを案内。bpyはプロジェクト依存として導入され、Blenderの別途インストールは不要と説明されている。

## 実行条件

- README記載: バックエンド依存をuvで導入し、フロントエンドをビルドしてFastAPIで起動する。bpyによる読み込み・ベイク・書き出しはヘッドレスでローカルCPU上で実行する。AI利用は任意のチャットUIでの手動入出力、またはGemini API連携。環境別の実動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick start: リポジトリをcloneし、uv syncでバックエンド依存を導入。frontendでbun installとbun run buildを実行し、uv run fastapi run main.pyで起動する。ブラウザーからリグ済みモデルをアップロードし、動作を記述して実行する。生成スクリプトはアップロードファイルを上書きするとREADMEに明記されているため、元ファイルを保持する場合は事前に複製する。

## 変更履歴

- 2027-01-01: 初回登録
