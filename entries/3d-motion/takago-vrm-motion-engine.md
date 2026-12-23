---
name: "VRM Motion Engine"
genre: "3d-motion"
url: "https://github.com/takago/VRM-Motion-Engine"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿のMotion Studioという名称に対し、READMEの現行操作案内はWebConsoleで、画像は旧名称時のものと明記。 自律行動は開発中。バックエンド、学習済みモデル、素材には個別の利用条件がある。"
repo: "takago/VRM-Motion-Engine"
stars: 0
forks: 0
open_issues: 0
size_kb: 1182
language: "Python"
created: "2026-12-14"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 44
commits_90d: 44
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2133917703849353675"]
fetched_at: "2026-12-23T10:39:43.765691+00:00"
---

# VRM Motion Engine

## 出来ること

- READMEによると、文章・音声指示からVRMAを生成し、VRMAや骨格データから動作を認識できる。現在姿勢を考慮した生成、連続再生、カメラやネットワーク映像のキャプチャに対応。REST、SSE、WebSocket、MCPを提供する。LLMによる自律行動は開発中。

## 目的・背景

- AIキャラクター、ゲーム、XRアプリケーション向けにモーション生成・認識・制御を共通サーバとして提供する。FusionVRMやMotionAI-DotNetから利用できる。

## 依存関係

- 生成にtext-to-vrma、認識にvrma-to-text、音声指示にvoice-to-vrma、映像キャプチャにvideo-to-vrmaを使用する構成。生成・認識・映像処理にはARDY、MG-MotionLLM、InstantHMRなどを利用する。

## 実行条件

- Linux x86_64、Git、Make、OpenSSL、Python 3、Docker Engine、Docker Compose v2.30以降。生成・映像キャプチャにはNVIDIA GPU、対応ドライバ、NVIDIA Container Toolkitが必要。認識はCPUでも動作するとREADMEに記載。マイク・カメラにはHTTPSまたはlocalhostを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone --recurse-submodules https://github.com/takago/VRM-Motion-Engine.git`
2. `cd VRM-Motion-Engine`
3. `make init`、`make config` を実行。
4. GPU不要のサンプル再生・APIのみなら `make up-api`。生成・認識には `make up`、映像キャプチャも使う場合は `make up-all`。
5. WebConsoleのAI機能では `.env` のモーション用キーを「API接続」に入力し、「モーション生成」で `Wave your right hand.` を指定する。音声にはASRとLLMの設定が必要。

## 変更履歴

- 2026-12-23: 初回登録
