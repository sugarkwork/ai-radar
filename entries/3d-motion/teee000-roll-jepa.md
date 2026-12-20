---
name: "Roll-JEPA"
genre: "3d-motion"
url: "https://github.com/teee000/Roll-JEPA"
flags: ["unverified"]
risk_notes: "成功率と学習時間は作者報告。実用・再現性は未検証。ライセンスは取得済み情報では不明。元投稿の真機動作・ミリ秒推論・ABPolicyは添付READMEで確認できないため除外。 GitHub APIでライセンスを確認できていません。"
repo: "teee000/Roll-JEPA"
stars: 526
forks: 95
open_issues: 5
size_kb: 1294
language: "Python"
created: "2026-12-15"
updated: "2026-12-19"
archived: false
license: "unknown"
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/NFT_Chen/status/2134633020338708696"]
fetched_at: "2026-12-20T22:14:29.208419+00:00"
---

# Roll-JEPA

## 出来ること

- 手首カメラ画像、エンドエフェクタ姿勢、タスクIDから操作を予測する方策を学習する。LIBEROの40タスクを共同学習し、作者は最良チェックポイントで1,934/2,000回（96.70%）の成功を報告。推論経路は19.88M、学習モデル全体は23.18Mパラメータ。

## 目的・背景

- 長い予測区間を短い遷移に分割し、専門家の行動を使って共有予測器を学習する。行動監督で制御に必要な表現の区別を保ち、専用の崩壊防止損失は使用しない。予測器は学習時のみ使用する。

## 依存関係

- 参照データのレンダリングはMuJoCo 3.3.7、robosuite 1.4.1、Gym 0.26.2を使用。LIBERO同梱要件のrobosuite 1.4.0、Gym 0.25.2とは異なる。LIBERO、レンダリング支援ファイル、変換済みHDF5データが必要。

## 実行条件

- READMEのレンダリング例はBashを前提とし、追加で40 GiB以上の空き容量を要求。作者は単一RTX 5090で学習約2時間と報告。OSの正式な対応範囲は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ModelScopeのRoll-JEPA配布ページからLIBERO-master.zip、4スイートのZIP、libero_render_support.zipを取得する。支援ZIP内のREADMEに従い環境を設定し、各記録状態から行動実行前の画像と姿勢を復元して224×224のデータを生成する。README記載の環境変数を設定し、同じシェルで評価する。元投稿は bash scripts/train_eval_roll_jepa.sh 44 を案内しているが、添付READMEの取得範囲では実行コマンドを照合できない。

## 変更履歴

- 2026-12-20: 初回登録
