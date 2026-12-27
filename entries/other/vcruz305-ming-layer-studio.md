---
name: "Ming Layer Studio"
genre: "other"
url: "https://github.com/vcruz305/ming-layer-studio"
repo: "vcruz305/ming-layer-studio"
license: "MIT"
stars: 10
language: "TypeScript"
created: "2026-12-08"
updated: "2026-12-09"
forks: 1
open_issues: 0
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 10
size_kb: 20359
archived: false
flags: ["unverified"]
risk_notes: "Generate/Decomposeには利用者が設定する推論エンドポイントが必要。README自身が、Pagesサイトからローカルサーバーへ直接接続する経路をリリーステスト待ちの未確認事項としている。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131154494448865538"]
fetched_at: "2026-12-27T22:45:14.515022+00:00"
---

# Ming Layer Studio

## 出来ること

- ブラウザー上で画像をレイヤー編集し、移動・回転・拡大縮小・並べ替え・不透明度・表示切替・色調整を行える。レイヤーを3D状に展開して重なりを確認できる。VTracerを使ったレイヤーのSVGパス化、レイヤー付きSVG、PNG、ZIP、OpenRaster（ORA）、プロジェクト形式（.mlsproj）の書き出しに対応するとREADMEに記載。画像生成とレイヤー分解には、利用者が設定したMing-Image推論エンドポイントが必要。

## 目的・背景

- フラット画像を編集可能なRGBAレイヤーに分解し、編集・ベクター化・書き出しするブラウザーベースのツール。READMEは、アプリ自体にバックエンドはなく、画像とプロンプトは設定した推論エンドポイントにのみ送られると説明している。

## 依存関係

- README記載のブリッジ経由の実行では、Ming-Imageコードとチェックポイントの事前準備が必要。ベクター化にはブラウザー内のWeb WorkerでVTracerを使用する。

## 実行条件

- デモモードは事前計算済みレイヤーが同梱されており、GPUや推論エンドポイントなしで編集・ベクター化・書き出しを試せる。Generate/Decomposeの利用には推論エンドポイントが必要。READMEはローカルのvLLM-Omniサーバー、HTTPSエンドポイント、または任意のブリッジを接続方法として案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- アプリを開き、デモピッカーからデモを選ぶとセットアップなしで編集を試せる。Generate/Decomposeを使う場合はREADMEの接続手順に従って推論エンドポイントを設定する。

## 変更履歴

- 2026-12-27: 初回登録
