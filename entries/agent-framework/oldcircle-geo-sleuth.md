---
name: "geo-sleuth"
genre: "agent-framework"
url: "https://github.com/Oldcircle/geo-sleuth"
flags: ["unverified"]
risk_notes: "定位精度は作者が掲載した個別実行の報告。2 mは一般的な精度保証ではなく、モデルや検索判断によって結果が変わる。独立した動作確認は行っていない。"
repo: "Oldcircle/geo-sleuth"
stars: 8958
forks: 1054
open_issues: 27
size_kb: 18306
language: "Python"
created: "2026-09-18"
updated: "2026-12-02"
archived: false
license: "MIT"
commits_30d: 9
commits_90d: 95
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/bkdgiffug/status/2123427326390104066"]
fetched_at: "2026-12-25T03:40:40.171110+00:00"
---

# geo-sleuth

## 出来ること

- 写真から撮影位置、カメラの向き、誤差半径、衛星画像による根拠、信頼度を出力する。作者は橋脚間隔や稜線、影などを手掛かりに候補を絞る方式を説明している。

## 目的・背景

- EXIFのGPS情報や文字がない写真でも、地理情報と画像内の形状を照合して撮影地点を探す。READMEの水田と高架橋の事例では±2 m、別事例では100 m以内と3 mを報告している。各事例は単一モデルによる一回の実行記録。

## 依存関係

- Python 3.10以上。SKILL.mdとPythonスクリプトを使用する。READMEではOpenStreetMap、標高データ、衛星タイル、ストリートビューを検索に利用すると説明している。個別のPythonパッケージ要件は提示されたREADMEでは確認できない。

## 実行条件

- READMEはSKILL.mdを読み、シェルコマンドを実行できるエージェントを想定する。作者が挙げる対応先はClaude Code、Codex、Cursor、Gemini CLI、OpenCode、GitHub Copilot。初回はdoctor.pyによる環境チェックを案内している。OSの対応範囲は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npx skills add Oldcircle/geo-sleuth` を実行して利用するエージェントを選択する。初回はインストール先のscripts/doctor.pyをエージェントに実行させ、失敗項目に対応する。その後、写真を渡して「find where this photo was taken」と依頼する。

## 変更履歴

- 2026-12-25: 初回登録
