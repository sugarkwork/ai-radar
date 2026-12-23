---
name: "ChakrView"
genre: "agent-framework"
url: "https://github.com/Abhimanyu-Vaishnav/ChakrViewLLM"
repo: "Abhimanyu-Vaishnav/ChakrViewLLM"
license: "Apache-2.0"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿本文はAlpha v0.11.0と記載するが、READMEは最新リリースをv0.10.0-alpha.2と記載。投稿の版とREADMEの版が一致するか確認できない。 投稿本文はAlpha v0.11.0と記載する一方、READMEの最新リリース表記はv0.10.0-alpha.2。対象版の違いを含め、v0.11.0の機能・条件はREADMEから確認できない。"
stars: 1
forks: 0
open_issues: 1
size_kb: 49997
language: "Python"
created: "2026-09-30"
updated: "2026-12-23"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/TheAbhimanyuX/status/2135748514265096691"]
fetched_at: "2026-12-23T20:20:16.686842+00:00"
---

# ChakrView

## 出来ること

- READMEは、253MパラメータのSLMと決定的なツール拡張エージェントを説明している。機能として、数学処理、自然言語によるツール振り分け、複数ソースのWeb検証、メモリ、ファイル操作、Python実行・編集を列挙している。これらはREADMEの説明であり、独立した動作確認結果ではない。

## 目的・背景

- READMEによると、ChakrGenesis300Mは低リソースのハードウェア向けにゼロから構築したSLM。事前学習20,000ステップと複数ターンのSFT 3,000ステップを記載している。

## 依存関係

- READMEでは音声モードに`pyttsx3`または`speech_recognition`を任意で使うと記載。その他の依存関係は添付READMEから確認できない。

## 実行条件

- READMEのQuickstartはPythonコマンドでCLI、ローカルWeb UI、任意の音声モードを起動する。OSやPythonのバージョン要件はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：`python experiments/chakr_300m/chat_300m.py`でCLIを起動（チェックポイントをHF Hubから自動取得）、`python experiments/chakr_300m/web_ui.py`でローカルWeb UIを起動。INT8出力は`python experiments/chakr_300m/export_int8_300m.py`。投稿本文には、投稿者がKaggleのCPUコンテナで`web_ui.py`を`subprocess.Popen`経由で起動しCloudflare TunnelでVercelフロントエンドへ公開したと述べているが、ここでは投稿者の報告として扱う。

## 変更履歴

- 2026-12-23: 初回登録
