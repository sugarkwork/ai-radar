---
name: "Vidu S3"
genre: "video-gen"
url: "https://github.com/shengshu-ai/Vidu-S3"
repo: "shengshu-ai/Vidu-S3"
license: "unknown"
stars: 565
language: "Python"
created: "2026-12-07"
updated: "2026-12-07"
forks: 78
open_issues: 1
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 43253
archived: false
flags: ["unverified"]
risk_notes: "投稿者は重みとコードをすべて公開したと述べているが、READMEでは重みの利用にHugging Faceアカウント、重みへのアクセス権、T5Gemmaの利用条件への同意が必要とされる。投稿者が述べるライブ配信の具体的な操作や品質は独立に確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/jackchen1919/status/2129950852349858040"]
fetched_at: "2026-12-08T10:42:45.012597+00:00"
---

# Vidu S3

## 出来ること

- 公式READMEによると、Avatarは肖像を口の動きや身体の動きと合わせてアニメーション化し、話しかけたり小道具を持つよう指示したりできます。Editingはテキストや参照画像を使い、カメラ映像または録画映像の外見・小道具・周囲をリアルタイムに編集します。ProとMiniのバックボーンおよびタスク別Refinerが記載されています。

## 目的・背景

- 公式READMEは、AvatarとEditingの推論コード、方向指示サービス、ブラウザクライアント、設定例、サンプル入力を含むリポジトリと説明しています。重みは実行時に別途取得します。

## 依存関係

- READMEの導入手順では、Python 3.14環境、S3-Engine・S3-Directorの依存関係、SageAttentionおよびFlashAttentionの配布wheelを使用します。重みの取得にはHugging Faceアカウントと対象重みへのアクセス権が必要で、T5Gemmaの利用条件への同意も求められます。

## 実行条件

- README記載のStudio構成はNVIDIA GPU 8基（各32 GB以上のVRAMを推奨）、モデル初回使用時のディスク容量70〜150 GB、DashScope APIキー、WebCodecs H.264対応ブラウザが必要です。オフラインCLIはNVIDIA GPU 4基が必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、Linux GPUサーバーでPython 3.14のconda環境を作成・有効化し、公式リポジトリをcloneして `pip install -r requirements.txt` を実行する流れです。重みへのアクセス権を設定したHugging Faceアカウントで `hf auth login` を実行します。Studio起動やCLIの詳しいコマンドはREADMEの各手順を参照してください。

## 変更履歴

- 2026-12-08: 初回登録
