---
name: "open-fusion-mcp"
genre: "3d-motion"
url: "https://github.com/legionsound/open-fusion-mcp"
flags: ["unverified"]
risk_notes: "READMEではmacOS（Apple Silicon）でのテストを記載。Windows対応は不明。掲載された性能値は作者による単一Macでの測定報告。投稿にあるFable 5.2、Real-ESRGAN、Depth Anything V2、RIFEとの連携はREADMEで確認できない。"
repo: "legionsound/open-fusion-mcp"
stars: 26
forks: 6
open_issues: 7
size_kb: 22976
language: "Python"
created: "2026-09-29"
updated: "2026-10-02"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 15
commit_cadence: "monthly"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/FelpsCrypto/status/2120642379007057978"]
fetched_at: "2026-12-20T21:39:18.168369+00:00"
---

# open-fusion-mcp

## 出来ること

- AIエージェントからDaVinci Resolve Fusionの編集可能なノードグラフを作成・更新し、タイトル、UIアニメーション、複数シーンを構築する。READMEによれば、シーン生成、キーフレーム操作、フレーム描画、コンタクトシート、書き込み結果の読み戻しに対応する。

## 目的・背景

- Fusionのノード構成や入力単位の違いを扱い、エージェントによるモーションデザイン制作と結果確認を支援する。作者はStudio 21.1で制作例と測定結果を報告している。

## 依存関係

- Python 3.12、DaVinci Resolve Studio 21.1、MCPクライアント。Figma転送にはFigma接続が必要。

## 実行条件

- README指定環境はmacOS（Apple Siliconでテスト）。Resolveの外部スクリプト設定をLocalにする。無料版は外部スクリプトを許可しない。編集対象を制限するプロジェクト許可リストが用意されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従いリポジトリを取得し、connectorディレクトリでPython 3.12の仮想環境を作成してrequirements.txtをインストールする。bin/fusion-connector doctorで環境を確認し、configで登録コマンドを表示する。MCPクライアントに登録してセッションを再起動する。自分のResolve環境からデータテーブルを生成し、Testbedという作業用プロジェクトを開く。エージェントにfu_version_infoの呼び出しとuse-fusionスキルの読み込みを依頼する。

## 変更履歴

- 2026-12-20: 初回登録
