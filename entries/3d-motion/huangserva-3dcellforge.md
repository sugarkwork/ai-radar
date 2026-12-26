---
name: "3D Model Studio / 3DCellForge"
genre: "3d-motion"
url: "https://github.com/huangserva/3DCellForge"
repo: "huangserva/3DCellForge"
license: "MIT"
stars: 2718
language: "JavaScript"
created: "2026-05-10"
updated: "2026-12-17"
forks: 442
open_issues: 5
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 10
size_kb: 156742
archived: false
flags: ["unverified"]
risk_notes: "画像からの3D生成は任意の外部プロバイダー/API設定に依存し、APIキーや利用条件、費用は各サービス側で確認が必要。Hunyuan3DはローカルAPIサーバーが必要。READMEの機能説明は独立した実機検証ではない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2133064579492307300"]
fetched_at: "2026-12-26T05:09:57.438375+00:00"
---

# 3D Model Studio / 3DCellForge

## 出来ること

- React Three Fiberを使ったWebGLビューアでGLB/GLTFモデルを表示し、ドラッグ回転・ズーム、部位の分離、モデル情報の確認、現在のシーンの書き出しができるとREADMEに記載。画像を入力してHyper3D Rodin、Tripo、Fal.ai、ローカルHunyuan3D APIなどから生成する経路と、ブラウザー側のJS Depthによる画像レリーフ生成も説明されている。生成機能はプロバイダーや設定に依存する。

## 目的・背景

- アップロードした参照画像やGLBを、生成・検査・プレゼン用のインタラクティブな3Dワークスペースで扱うReact + Three.jsのプロトタイプ。モデルライブラリ、中央ステージ、右側のツール領域を備える。

## 依存関係

- README記載の主な技術はReact、Vite、Three.js、React Three Fiber、Drei、Framer Motion。画像からの生成には選択したクラウドプロバイダーのAPIキー、またはローカルHunyuan3D APIサーバーが任意で必要。OpenAI APIキーは画像理解機能を有効にする任意設定。

## 実行条件

- Node.js/npmの具体的なバージョン要件はREADMEに記載なし。基本起動手順は `npm install`、`npm run dev`。生成バックエンドを使う場合は `.env.local` の設定と `npm run dev:api` も記載されている。キーを設定しない場合はローカルのファイル名/メタデータ推定を使うとREADMEに説明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得して `npm install`、`npm run dev` を実行し、端末に表示されたVite URLを開く。既存モデルはNew Uploadから `.glb` または自己完結型 `.gltf` を読み込める。画像からの生成を使う場合は `.env.example` を `.env.local` にコピーし、利用するプロバイダーのキー等を設定してバックエンドを起動する。

## 変更履歴

- 2026-12-26: 初回登録
