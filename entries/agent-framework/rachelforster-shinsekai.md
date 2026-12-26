---
name: "Shinsekai"
genre: "agent-framework"
url: "https://github.com/RachelForster/Shinsekai"
repo: "RachelForster/Shinsekai"
license: "unknown"
stars: 944
language: "Python"
created: "2026-04-27"
updated: "2026-12-26"
forks: 110
open_issues: 51
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 126698
archived: false
flags: ["unverified"]
risk_notes: "READMEの提示範囲では、実行環境の詳細な要件や導入手順を確認できない。GitHub API上のライセンス表示はunknownで、利用条件は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2124012432540516428"]
fetched_at: "2026-12-26T08:52:42.020572+00:00"
---

# Shinsekai

## 出来ること

- 公式READMEでは、Galgame・otome・ストーリー型RPG向けのデスクトップコンパニオン兼ビジュアルノベル演出環境として説明されている。LLMによる会話・ストーリー進行、背景・BGM・効果音の切り替え、分岐選択肢と親密度・ステータス更新、ComfyUIを使ったCG生成、画面共有とローカルOCRによる画面認識、キャラクター別セーブ、関係グラフ、知識ベース、デスクトップエージェント、プラグイン・MCP連携を挙げている。アバター形式には静止画、透過動画、MMD、実験的なLive2Dが含まれる。これらはREADMEに記載された機能説明であり、個別環境での動作や効果を独立に検証したものではない。

## 目的・背景

- キャラクターとの対話や分岐型ストーリーを、アバター、音声、画面認識、長期記憶と組み合わせてデスクトップ上で扱うことを目的とするプロジェクト。READMEは英語・簡体字中国語・日本語のUIおよびプロンプトテンプレートを記載している。

## 依存関係

- READMEには、機能に応じた構成要素としてComfyUI、RapidOCR、llama.cpp、SQLite・FTS5・ONNX、Qwen3系GGUFモデル、Sherpa-ONNX、複数のTTS/ASRバックエンド、Pi Agent、プラグインSDK、MCPが記載されている。ポータブル版には埋め込みPythonランタイム等が含まれるとの説明もある。機能ごとの依存条件や個別環境での必要性はREADMEの提示範囲から確定できない。

## 実行条件

- READMEはデスクトップ版に加え、Android arm64-v8a向けビルドの提供を記載している。Android版はTauri v2とChaquopy（埋め込みPython 3.13）を使用すると説明されている。デスクトップ版の対応OS、最低要件、詳細な導入手順は提示されたREADME範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはポータブル版について「Download, extract, add your LLM API key, and launch」と案内している。これはREADME上の案内であり、利用環境での実行確認はしていない。

## 変更履歴

- 2026-12-26: 初回登録
