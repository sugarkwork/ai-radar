---
name: "Poseforge"
genre: "3d-motion"
url: "https://github.com/wolfgangjblack/poseforge"
repo: "wolfgangjblack/poseforge"
license: "MIT"
stars: 9
language: "TypeScript"
created: "2026-07-07"
updated: "2026-07-12"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4130
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・効果および利用条件は独立検証されていない。READMEではGeminiとMeshyのAPIキーが必要とされ、プロバイダー利用料は利用者負担と説明されている。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2133283521905193352"]
fetched_at: "2026-12-25T17:47:15.519517+00:00"
---

# Poseforge

## 出来ること

- READMEによると、Poseforgeはブラウザーで使うキャラクタースタジオ。画像またはテキストからキャラクターの抽出、正面・側面・背面のシート作成、Meshyによる3Dメッシュ生成と自動リグを行い、three.jsのエディターでポーズを編集できる。自分のGLBを取り込んでリグまたはポーズ工程から始めることもできる。関節の直接操作、15°単位のスナップ、左右ミラー、関節角度の調整、CMUモーションキャプチャ由来のポーズ・クリップ、2Dスティックフィギュアで描いた部位別ポーズを説明している。ポーズをタイムラインのキーフレームにし、画像や動画の生成工程へ進められる。これらはREADMEに記載された機能で、独立した動作確認結果ではない。

## 目的・背景

- キャラクターの参照画像から、メッシュ・リグ・ポーズ・アニメーション素材までを編集可能な工程として扱い、各段階の素材やバージョンを再利用できるようにすることをREADMEで掲げている。

## 依存関係

- README記載のスタックはNext.js 15、React 19、TypeScript 5、three.js r177。画像・動画生成にはGemini API、画像からの3D生成と自動リグにはMeshy APIを使う。利用者自身のAPIキーが必要で、プロバイダー利用料は利用者負担とREADMEに記載。

## 実行条件

- READMEの手順は、リポジトリをcloneし、`npm install`、`npm run dev`を実行するもの。Node 18.18以上と、WebGL2およびIndexedDBを利用できる現行のChrome、Edge、Firefox、Safariが必要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `git clone https://github.com/wolfgangjblack/poseforge`、`cd poseforge`、`npm install`、`npm run dev`の順に実行する。起動後、上部のAPI keysからGeminiとMeshyの自分のキーを設定する。READMEでは、キーはブラウザーのIndexedDBに保存され、アプリのプロキシ経由で各プロバイダーへ送信されると説明している。

## 変更履歴

- 2026-12-25: 初回登録
