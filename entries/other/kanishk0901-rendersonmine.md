---
name: "RendersOnMine"
genre: "other"
url: "https://github.com/kanishk0901/RendersOnMine"
repo: "kanishk0901/RendersOnMine"
license: "unknown"
stars: 5
language: "Python"
created: "2026-12-23"
updated: "2026-12-23"
forks: 1
open_issues: 1
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 948
archived: false
flags: ["unverified"]
risk_notes: "READMEはベンチマーク記録4,231件を収録すると述べていますが、記録の出所や網羅性はREADME上で確認できません。推定は実行可能性や必要VRAMの保証ではなく、ドライバー、オフロード設定、第三者ノード、重み、ファイルサイズも検証しません。リポジトリのライセンスは不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/twryunosuke/status/2136299081752629491"]
fetched_at: "2026-12-26T22:39:28.780188+00:00"
---

# RendersOnMine

## 出来ること

- ComfyUIのモデル名または保存済みワークフローJSONを確認し、近い条件の成功記録やメモリ失敗記録を使ってGPU上での実行見込みを表示する。モデル単体の確認、システム情報の表示、オフラインのベンチマーク記録検索、手元の実行記録を使う詳細比較に対応するとREADMEは説明している。

## 目的・背景

- モデルやワークフローを実行する前に、GPUのメモリ圧迫や類似条件での記録を確認するためのデスクトップツールおよびCLI。結果は参考となる推定で、実行可能性や最低VRAM要件を確定するものではない。

## 依存関係

- Windowsデスクトップ版はMicrosoft Edge WebView2 Runtimeが必要。Python CLIはPython 3.12以降。READMEではCLIは標準ライブラリのみを使うと記載。

## 実行条件

- READMEが対象として説明するデスクトップビルドとテスト環境はWindows x64。配布物はWindows x64実行ファイル、Python wheel、ソースアーカイブ。ComfyUIの保存済み0.4 editor JSONは最大8 MiBまで対応し、API prompt exportとv1 graphは非対応。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python環境ではwheelを `python -m pip install ./rendersonmine-0.2.0-py3-none-any.whl` でインストールし、`python -m rendersonmine --check "FLUX.1 Schnell"` でモデルを確認する。保存済みワークフローは `python -m rendersonmine workflow.json --check --json` で確認できる。READMEにはWindowsデスクトップ版の起動方法も記載されている。

## 変更履歴

- 2026-12-26: 初回登録
