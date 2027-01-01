---
name: "Reef"
genre: "agent-framework"
url: "https://github.com/Human-Agent-Society/reef"
repo: "Human-Agent-Society/reef"
license: "Apache-2.0"
stars: 7624
language: "Python"
created: "2026-08-31"
updated: "2027-01-01"
forks: 775
open_issues: 272
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 84668
archived: false
flags: ["unverified"]
risk_notes: "READMEは2026-11時点でcontrol plane＋workers構成へリファクタリング中とし、一部のレシピや例がmainで失敗する可能性を記載。個別レシピの現行動作はREADMEだけでは確認できない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/hsianghui/status/2138821709000249762"]
fetched_at: "2027-01-01T03:36:50.312255+00:00"
---

# Reef

## 出来ること

- モデルへの推論リクエストとそのフィードバックを記録し、記録を学習サンプルにしてモデル重みまたはハーネス（プロンプト、ルール、スキル）を更新する構成を提供する。評価で提供対象を決め、バージョン履歴を保持する。READMEは重み学習にSlime、SGLang、Tinker、ハーネス最適化にモデルAPIを使う方法を挙げている。

## 目的・背景

- エージェントを構成するモデルとハーネスの両方を、実際の利用とフィードバックから改善したい開発者・研究者向けとして説明されている。

## 依存関係

- クイックスタートではuv、git-lfs、OpenAI APIキーまたはOllamaを使用。Ollama利用時はAPIキー不要とREADMEに記載。重み学習では学習可能なモデルと対応GPUスタックまたはTinkerが必要とされる。

## 実行条件

- READMEのバッジはPython 3.12以上を示す。クイックスタートはuvが必要に応じてPython 3.12を取得すると説明し、GPUなしでの起動例を掲載。GPU要件は重み学習とハーネス最適化で異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の例では、git-lfsを初期化し、公式リポジトリをclone、Python 3.12の仮想環境を作成してeditable installし、REEF_TOKENと上流APIキーを設定して `reef serve --provider openai` を起動する。続いてシナリオを作成し、推論をReef経由で呼び出して、返されたreceiptを参照するフィードバックを送る。

## 変更履歴

- 2027-01-01: 初回登録
