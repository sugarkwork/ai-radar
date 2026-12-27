---
name: "recalibench"
genre: "eval"
url: "https://github.com/dagap/recalibench"
repo: "dagap/recalibench"
license: "MIT"
stars: 0
language: "HTML"
created: "2026-11-22"
updated: "2026-12-01"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 31
size_kb: 1316
archived: false
flags: ["unverified"]
risk_notes: "ベンチマーク結果、費用、レイテンシはREADME著者の報告で、独立実測ではない。記載された手順の再現性は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2124858162150809692"]
fetched_at: "2026-12-27T13:32:32.310831+00:00"
---

# recalibench

## 出来ること

- 確率モデルやLLM APIの予測確率について、独自ドメインのラベル付きサンプルを使って信頼度と実際の正答率のずれを測り、再学習なしで後処理校正する。READMEでは校正前後のECE、正確度、Brier skill、しきい値に応じた自動処理率などを評価対象としている。

## 目的・背景

- モデルが示す信頼度を自動処理の判断に使うには、その確率が実際の正答率に見合っているか確認する必要がある、という目的で作られたプラグイン式の評価フレームワーク。README掲載のJev評価は公開データ由来の3タスクを各3,000件用意し、60/20/20に分割、校正器選択後にホールドアウトのテストデータで評価したと説明している。数値はREADME著者による報告。

## 依存関係

- READMEによると、データセット、タスク、モデル、校正器はそれぞれPythonファイル1つと設定ファイル1つで追加するプラグイン式。個別の依存パッケージ一覧やバージョンはREADMEの確認範囲に記載がない。

## 実行条件

- Jevの評価はTypeSafe Jevのホスト型System One APIを使用したとREADMEに記載。Layaの例はローカルGPU（RTX 2080 Ti）で、APIキー不要と説明されている。Laya実行例では端末で`make laya-serve`、別端末で`make all MODE=live`を実行する。環境全般の依存バージョンや必要なアカウント条件はREADMEの確認範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにあるLayaの実行例では、端末1で`make laya-serve`を起動し、端末2で`make all MODE=live`を実行する。READMEはサーバーがlocalhost限定で起動し、アダプターが初回呼び出し前にチェックポイントのリビジョンを確認すると説明している。

## 変更履歴

- 2026-12-27: 初回登録
