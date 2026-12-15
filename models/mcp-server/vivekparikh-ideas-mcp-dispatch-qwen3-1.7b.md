---
name: "mcp-dispatch (Qwen3-1.7B)"
genre: "mcp-server"
url: "https://huggingface.co/vivekparikh-ideas/mcp-dispatch-qwen3-1.7b"
model: "vivekparikh-ideas/mcp-dispatch-qwen3-1.7b"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "評価値は作者が記載したベンチマーク結果で、独立検証ではない。学習データとデータ作成手順、非公開評価セットは未公開。README記載の利用条件は候補ツールを最大5件、入力約1,000トークン以内とする。"
downloads: 335
likes: 7
created: "2026-11-30"
updated: "2026-12-08"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/rS_alonewolf/status/2127802906883854801"]
fetched_at: "2026-12-15T08:07:33.291781+00:00"
---

# mcp-dispatch (Qwen3-1.7B)

## 出来ること

- ユーザー依頼とMCPツール候補の短い一覧を受け取り、ツール名と引数を含むJSON-RPC tools/call、必須引数が欠けている場合の確認要求、または該当ツールなしを表すJSONを1つ出力する。ツールの実行は行わず、実行判断はホスト側が担う。作者の説明では、Dispatcherが出力をツールのJSON Schemaで検証する。

## 目的・背景

- 大規模なツール一覧からの検索はホスト側のツール検索に任せ、絞り込んだ候補からの選択と引数作成をローカルの小型モデルに担当させる構成。作者は、クラウドLLMへのツール定義送信やAPI呼び出しを減らせる用途を挙げるが、実際の費用削減額は示されていない。

## 収録ファイル

- 配布ページの説明では、Qwen/Qwen3-1.7BをLoRA微調整して統合した16-bit重み。Apache-2.0と記載。コード、LoRAアダプター、GGUF版は別の配布先として案内されている。

## 実行条件

- 作者READMEではPython環境でDispatcherを利用し、transformersバックエンド、またはGPUサーバー向けの任意のvLLMバックエンドを案内。別途Qwen3トークナイザーを用い、ツール候補と依頼を約1,000トークン以内に収める。候補は最大5件。モデルはQwen3のnon-thinkingモードと学習時の固定プロンプトを前提とし、直接異なるプロンプトで呼ぶと性能が落ちると作者は説明している。

対応言語: 英語。モデルカードは英語のみ対応と明記。（出典: https://huggingface.co/vivekparikh-ideas/mcp-dispatch-qwen3-1.7b）
日本語対応: 日本語対応は確認できず、モデルカードは英語のみと記載。日本語の依頼やツール説明への対応は不明。（出典: https://huggingface.co/vivekparikh-ideas/mcp-dispatch-qwen3-1.7b）

## 使い方

- 公式READMEの例では、`from mcp_dispatch import Dispatcher`、`Dispatcher.from_pretrained("vivekparikh-ideas/mcp-dispatch-qwen3-1.7b")`で読み込み、MCP `tools/list`形式（`name`、`description`、`inputSchema`）の候補を`dispatcher.dispatch(依頼, tools)`に渡す。返却結果のkindに応じて、tool_callならホスト側で実行、needs_clarificationなら不足項目を確認、no_toolなら別の応答経路へ渡す。出力の実行前にホスト側の確認ゲートを設けることもREADMEで推奨されている。

## 変更履歴

- 2026-12-15: 初回登録
