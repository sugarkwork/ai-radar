---
name: "Microsoft GraphRAG"
genre: "rag"
url: "https://github.com/microsoft/graphrag"
repo: "microsoft/graphrag"
license: "MIT"
stars: 37285
language: "Python"
created: "2024-03-27"
updated: "2026-12-21"
forks: 3970
open_issues: 81
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 9
size_kb: 209435
archived: false
flags: ["unverified"]
risk_notes: "READMEでは研究プロジェクトで、現在は主にメンテナンスモードと説明されている。新機能や新規PRは受け付けず、バグ修正と依存関係更新を行う方針。インデックス作成には費用がかかる可能性があるため、小規模から始めるよう案内されている。Microsoftの公式サポート製品ではない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Luckyjlg5ir/status/2133357901129392419"]
fetched_at: "2026-12-25T23:34:27.529570+00:00"
---

# Microsoft GraphRAG

## 出来ること

- 非構造化テキストからLLMを用いて意味のある構造化データを抽出するデータパイプライン／変換ツール。ナレッジグラフのメモリ構造を用いてLLM出力を強化する方法を提示している。

## 目的・背景

- グラフを使って質問応答向けの対象を絞ったコンテキストを形成する機能を探る研究プロジェクト。READMEでは、非公開データに対するLLMの推論支援を用途として案内している。

## 依存関係

- READMEには依存関係の詳細は記載されていない。

## 実行条件

- READMEはコマンドラインのクイックスタートと公式ドキュメントを案内しているが、対応OSや具体的な実行環境の条件は記載していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、公式ドキュメントのコマンドラインクイックスタートを参照する。マイナーバージョン更新時は `graphrag init --root [path] --force` を実行するよう記載されている。設定とプロンプトが上書きされるため、事前にバックアップする。

## 変更履歴

- 2026-12-25: 初回登録
