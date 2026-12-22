---
name: "omp-persistent-mode"
genre: "coding-agent"
url: "https://github.com/MiaAI-Lab/omp-persistent-mode"
license: "unknown"
flags: ["unverified"]
risk_notes: "検証ゲートは設定したコマンドの終了コードに依存する。輪数・時間の上限は課金上限を保証しない。 GitHub APIでライセンスを確認できていません。"
repo: "MiaAI-Lab/omp-persistent-mode"
stars: 113
forks: 12
open_issues: 4
size_kb: 54
language: "TypeScript"
created: "2026-12-19"
updated: "2026-12-20"
archived: false
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2134831644414714293"]
fetched_at: "2026-12-21T07:26:28.882709+00:00"
---

# omp-persistent-mode

## 出来ること

- READMEによると、OMPの主エージェントを複数ラウンド継続させ、read・grep・globに制限した専門エージェントを並列実行できる。外部処理の待機、手動中断、再起動後の一時停止、任意の検証コマンドによる完了判定も提供する。

## 目的・背景

- 単一の目標に向けた作業をsession_stopフックで継続する。検証コマンドを事前設定すると、終了コード0の場合のみ完了を受け付ける。非ゼロ終了では次ラウンドに失敗出力を渡すとREADMEは説明する。

## 依存関係

- READMEでは実行時の追加依存関係なしとされる。Oh My PiのExtensionAPI、session_stop、runSubprocess、プラグイン設定機構を利用する。

## 実行条件

- OMPに組み込まれたBunでTypeScript/ESMを実行する。検証コマンドは実行ディレクトリで利用者の権限により動く。既定タイムアウトは30秒。秘密情報を出力するコマンドは避ける。出力の一部がセッション状態に保存される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `omp plugin install github:MiaAI-Lab/omp-persistent-mode` を実行する。
2. `omp plugin list` と `omp plugin doctor` で確認する。既存セッションでは `/reload` を実行する。
3. 待機中または一時停止中に `/persistent verify npm test` を設定する。
4. `/persistent start --rounds 10 Fix the failing parser tests` で開始する。

## 変更履歴

- 2026-12-22: 初回登録
