---
name: "TextGrad"
genre: "prompt-design"
url: "https://github.com/zou-group/textgrad"
repo: "zou-group/textgrad"
license: "MIT"
stars: 3819
language: "Python"
created: "2024-06-11"
updated: "2025-07-25"
forks: 299
open_issues: 68
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 10442
archived: false
flags: ["unverified"]
risk_notes: "READMEではLiteLLMベースの新エンジンを実験的と説明し、テスト中としている。各外部モデルの利用条件や実行環境の詳細はREADMEだけでは確認できない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136568163445952867"]
fetched_at: "2026-12-25T22:35:33.358637+00:00"
---

# TextGrad

## 出来ること

- LLMが返すテキストフィードバックを「テキスト勾配」として扱い、回答、コード、解答、分子、プロンプトなどの変数を最適化するためのAPIを提供する。READMEの例では、回答を評価する自然言語の損失指示を作り、loss.backward() と optimizer.step() を使って回答を更新している。

## 目的・背景

- テキストに対するフィードバックを用いて、PyTorchの自動微分に似た最適化の流れを構成することを目的としている。

## 依存関係

- READMEでは新しいLiteLLMベースのエンジンについて、litellmが対応するモデルを利用できると説明している。依存パッケージの完全な一覧はこのREADMEの確認範囲では特定できない。

## 実行条件

- READMEのチュートリアル案内では、LLMを実行するにはOpenAIまたはAnthropicのキーが必要とされている。新しいLiteLLMエンジンでは、使用するエンジンに関連する環境変数を設定するよう案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickStart例では、textgradを読み込み、tg.set_backward_engine("gpt-4o", override=True) でバックワードエンジンを設定する。tg.BlackboxLLMで回答を生成し、回答をtg.Variableとして扱い、tg.TextLossに評価指示を渡して損失を計算する。その後、loss.backward() と optimizer.step() を呼び出して回答を更新する。

## 変更履歴

- 2026-12-25: 初回登録
