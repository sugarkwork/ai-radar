---
name: "Claude Endpoint Mapper"
genre: "model-serving"
url: "https://github.com/phly95/claude-endpoint-mapper"
repo: "phly95/claude-endpoint-mapper"
license: "MIT"
stars: 5
language: "PowerShell"
created: "2026-11-22"
updated: "2026-11-22"
forks: 2
open_issues: 4
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 40
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2124806668223406131"]
fetched_at: "2026-12-27T10:44:25.779414+00:00"
---

# Claude Endpoint Mapper

## 出来ること

- Anthropic互換エンドポイントから取得したモデルを、Claude DesktopとClaude CodeのSonnet、Opus、Haiku、Fable、Mythosの各スロットに割り当てます。モデルピッカー用の表示名も設定できます。READMEによると、適用時にClaude Desktopの設定を更新し、同梱JavaScriptの検証処理とElectronの整合性メタデータもパッチします。

## 目的・背景

- READMEでは、Claude Desktopの同梱JavaScriptがAnthropic以外のモデル名をスロット設定から除外するため、エンドポイントのモデルを使えるよう検証処理を変更すると説明しています。

## 依存関係

- Windows PowerShell 5.1が必要で、READMEには追加依存やインストールは不要とあります。対象エンドポイントはAnthropic Messages APIに対応し、`/v1/models`または`/models`でモデル一覧を提供する必要があります。

## 実行条件

- README記載の対応OSはWindows 10/11です。Claude Desktopを対象にする場合は同アプリのインストールが必要です。APIキーを入力する場合、READMEによるとClaude Desktopのローカル設定ファイルに平文で保存されることがあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、`EndpointMapper-GUI.ps1`をダブルクリックするか、`powershell -ExecutionPolicy Bypass -File .\EndpointMapper-GUI.ps1`で起動します。エンドポイントURLと認証方式を入力してモデル一覧を取得し、各モデルの階層と必要に応じて表示名を設定します。適用先を選んでApplyを押します。Claude Desktopに適用するとアプリが終了して再起動します。

## 変更履歴

- 2026-12-27: 初回登録
