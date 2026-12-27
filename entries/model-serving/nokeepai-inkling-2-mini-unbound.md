---
name: "Inkling-2-Mini-Unbound"
genre: "model-serving"
url: "https://github.com/nokeepai/inkling-2-mini-unbound"
repo: "nokeepai/inkling-2-mini-unbound"
license: "unknown"
stars: 42
language: "Python"
created: "2026-11-21"
updated: "2026-11-29"
forks: 6
open_issues: 2
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 11
size_kb: 34590
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、Unboundは有害・危険・違法な依頼にも詳細に応じると作者が説明しています。利用時は独自の安全対策が必要です。リポジトリのライセンスは確認できていません。評価値はREADMEに掲載された作者側の報告で、独立検証ではありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2124790690844430462"]
fetched_at: "2026-12-27T10:55:37.027727+00:00"
---

# Inkling-2-Mini-Unbound

## 出来ること

- READMEによると、Inkling-2-Mini-UnboundはInkling 2 Miniをベースに拒否動作を取り除いたモデルです。READMEはTransformers、SGLang、vLLMでの利用を挙げ、同リポジトリには学習・評価コード、設問ごとの結果、図表、モデルカード本文があると説明しています。モデル重みはHugging Faceで配布されると記載されています。

## 目的・背景

- 作者は、Unbound v3およびPrime v1.0の利用者から長いエージェント実行やコード・創作の思考中にループが報告されたため、Primeアダプターを追加学習したと説明しています。Unbound v3.1はUnbound v2.1に更新版Primeアダプターを適用したもの、Prime v1.1は元のInkling 2 Miniに同アダプターを適用したものとされています。READMEではUnboundが有害・危険・違法な依頼に応じる性質を明記しています。

## 依存関係

- READMEは対応する実行系としてTransformers、SGLang、vLLMを挙げています。個別の依存パッケージ一覧やバージョン条件は、このREADME本文では確認できません。

## 実行条件

- READMEでは、Unboundの通常モデルをGPUサーバー向け、GGUF版をllama.cpp・LM Studio・Ollamaで使う形式として案内しています。Blackwell GPU向けの単一ファイル版も記載されています。具体的なGPUメモリ要件や実行環境のバージョン条件はREADME本文で確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは、モデルを実行する場合は対応するHugging FaceモデルページのQuick startから始めるよう案内しています。このREADME本文自体には、コマンドを含む実行手順は記載されていません。

## 変更履歴

- 2026-12-27: 初回登録
